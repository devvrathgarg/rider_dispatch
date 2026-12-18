# Decisions

Every non-obvious choice: the options considered, and why one won. Append, never
rewrite. A decision that changes gets a new entry superseding the old one, so the
reasoning as it stood at the time stays readable.

Entries 1-4 were chosen by Devvrath from stated options. Entries 5-8 were made by
default before the "ask, don't pick" rule existed; they are marked as such and open to
being reopened.

---

## 1. The simulator writes rider state; the service only reads

**Date:** 2026-09-09 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| Service claims the rider atomically | `/assign` picks the best rider and flips it free to busy in one indivisible step (Lua script, or `WATCH`/`MULTI`). Correct even with many dispatchers. Costs a Lua script to write and debug, and makes the service a writer. |
| **Service reads only, simulator writes** (chosen) | `/assign` is a pure query: read cell sets, read rider hashes, rank, return an id. The simulator marks the rider busy after it gets the answer. No atomicity machinery at all. |
| Simulator sends candidates in the request body | Service never touches Redis. Fewest moving parts, but deletes the H3 spatial index, which is the part worth learning. |

**Why**

The simulator is single-threaded and the only writer in the system, so there is no
second actor to race against. The atomic claim would defend against a concurrency that
does not exist yet, and an unused defence is a thing that rots: written now, never
exercised, then trusted later without evidence.

**What this gives up, precisely**

With two dispatchers, two concurrent `/assign` calls can read the same free rider and
both return it. The window is the gap between the service's read and the simulator's
write. The fix is known and named: move select-and-claim into one Lua script so
read-rank-write runs atomically inside Redis, or take a short-lived `SET NX` lock on the
rider id before returning it. Not built, deliberately.

**Revisit when:** more than one process assigns orders, or `/assign` is called by
anything other than the simulator.

---

## 2. Fixed k-ring candidate search, not expanding rings

**Date:** 2026-09-09 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Fixed `k`, configurable** (chosen) | One `grid_disk(cell, K)`, one `SUNION`, one code path. Constant, predictable work per request. Orders with nobody free in range go unassigned and retry on a later tick. |
| Expand until found, capped at `MAX_K` | Try k=0, then 1, 2, stopping at the first ring that yields a free rider. Fewer unassigned orders, but a loop of Redis round-trips per request and a correctness trap (below). |
| Scan every rider | Trivially correct, no index needed. Deletes the spatial-lookup exercise, and is O(riders) per order. |

**Why**

The expanding version has a bug that is easy to ship and hard to see: **the first ring
containing a rider is not the ring containing the nearest rider.** Hex-ring distance is
not metric distance. A rider at the far edge of ring 1 can be further from the
restaurant than a rider at the near edge of ring 2, so stopping at the first non-empty
ring returns a rider that is merely close enough, while reporting itself as nearest.

Fixing `K` and ranking every candidate in the whole disk sidesteps this: the search area
is decided once, and within it the ranking is honest.

**Sizing note**, measured with h3 4.5.0 rather than quoted from a doc table:

| | |
| --- | --- |
| Average edge length at res 8 | 0.531 km |
| Average cell area | 0.737 km2 |
| Centre-to-centre spacing | 0.920 km |
| `grid_disk(cell, 2)` | 19 cells |
| Reach, centre to outer centre | 1.84 km |
| Reach, outer boundary | 2.37 km |

**`k=2` is NOT a 2.4 km radius**, and entry 20 records measuring this the hard way. The
disk is a hexagonal region whose furthest corner is ~2.37 km out but whose flat sides are
nearer, and it is centred on the restaurant's **cell**, not the restaurant, so the whole
region is offset by up to ~0.53 km. Two restaurants whose nearest rider sat at the same
1.84 km were measured one inside its disk and one outside. The honest phrasing is "a
hexagonal region roughly 1.8-2.4 km across, offset by where the restaurant falls inside
its cell". An earlier version
of this entry said 0.46 km edge and about 2 km reach, from memory rather than from the
library; the numbers above were run.

**What this gives up, precisely**

Orders with no free rider inside `K` stay unassigned until a later tick. That is a number
worth logging rather than hiding: unassigned attempts per tick is the signal that either
`K` is too small or the fleet is too small, and those two causes look different over
time.

**Revisit when:** the unassigned rate is high, or `K` needs to vary by area density
instead of being one global constant.

---

## 3. Riders interpolate position every tick, rather than teleporting at ETA

**Date:** 2026-09-09 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Interpolate each tick** (chosen) | Each 10s tick a moving rider advances along the straight line toward its target by speed times 10s (about 69 m at 25 km/h), and is re-indexed when it crosses into a new H3 cell. Positions are always truthful. Costs movement code plus Redis writes every tick. |
| Teleport at ETA | On assignment, compute the arrival tick; the stored position stays at the origin until then, then jumps. Much less code, no per-tick writes. Mid-trip positions are wrong. |

**Why**

Teleporting is unobservable *today*, because busy riders are not dispatch candidates and
nothing reads a position mid-trip. That is exactly what makes it dangerous. The day
anything does read it (chaining a second order onto a rider already moving, reassigning
in flight, plotting the fleet, measuring utilisation) the wrong answers arrive as
plausible data rather than as a crash. A bug that surfaces as a slightly-off number is
far more expensive than one that throws.

The interpolated version is also the one that stays meaningful when the OSRM provider
lands, since real movement follows a route rather than appearing at a destination.

**What this gives up, precisely**

Per-tick writes scale with the number of moving riders: one position update per rider
per tick, plus two set operations on each cell crossing. At a few hundred riders this is
nothing. If it ever matters, the fix is to batch a tick's updates into one Redis
pipeline, not to go back to teleporting.

**Revisit when:** movement writes dominate Redis traffic.

---

## 4. Two legs, and the rider goes free where it dropped off

**Date:** 2026-09-09 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Two legs, rider stays put** (chosen) | rider to restaurant (pickup), restaurant to customer (dropoff). The rider goes free at the customer's location and waits there. |
| Two legs, then return to base | Same, plus a drive back before going free. One more leg and one more state; models a fleet that actually returns somewhere. |
| One leg, dropoff only | Travel time is restaurant to customer only; `delivered = assigned + ETA`. Least code. |

**Why**

The one-leg version removes rider-to-restaurant time, which *is* the basis for
nearest-rider dispatch. Without it every free rider has identical cost and the
assignment decision becomes arbitrary. It would simulate away the thing being simulated.

Staying put at the customer beats returning to base because it lets rider distribution
emerge from where demand actually was, instead of being reset to a fiction after every
order. That emergent drift (riders pooling in busy areas, deserts forming elsewhere) is
the behaviour worth watching in a dispatch simulator.

**Revisit when:** modelling shift ends, break locations, or deliberate repositioning of
idle riders.

---

## 5. `TravelTimeProvider` takes one origin and N destinations

**Date:** 2026-09-09 - **Decided by:** default, not separately decided. Open to reopening.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **`travel_times(origin, [dest, ...]) -> [seconds, ...]`** (chosen) | Matches how dispatch queries: one restaurant against every candidate rider. Matches OSRM's `/table` endpoint, which answers exactly this in one request. A single pair is a one-element list. |
| `travel_time(origin, dest) -> seconds` | Simpler to read and to call. Makes the future OSRM provider fire one HTTP request per candidate rider, per assignment. |

**Why**

The interface exists so an OSRM provider can drop in later, so the signature should be
the one that lets OSRM be implemented well. The scalar form would quietly turn one
assignment into N network calls, and the only fix at that point is changing the
interface and every caller, which is the exact cost the interface was meant to avoid.

Haversine is indifferent to the shape, so the batch form costs nothing now.

**Why this should have been asked:** it constrains the signature of the cost function,
which Devvrath is writing.

**Revisit when:** now, if preferred. Changing it later means touching the cost function.

---

## 6. `Protocol`, not an abstract base class

**Date:** 2026-09-09 - **Decided by:** default, not separately decided. Open to reopening.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **`typing.Protocol`** (chosen) | Structural typing. `HaversineProvider` inherits from nothing and satisfies the protocol by having the right method. Type checkers verify the match; nothing is enforced at runtime. |
| `abc.ABC` plus `@abstractmethod` | Nominal typing. Every provider must subclass. Python refuses to instantiate a subclass that forgot a method, which is a runtime guarantee a Protocol does not give. |

**Why**

An ABC makes providers depend on this module in order to be providers. A Protocol
inverts that: a provider is anything shaped correctly, so an OSRM class in its own file
needs no import from `travel.py`, and a test double can be a tiny local class with no
inheritance at all.

The runtime safety given up is small here, because there is exactly one method. A
forgotten `travel_times` fails on the first call, loudly, rather than lurking.

**Revisit when:** the interface grows enough methods that "did I implement all of them"
becomes a real question, or providers need shared behaviour rather than just a shared
shape. An ABC can hold common code; a Protocol cannot.

---

## 7. `step_toward` sits outside the provider interface

**Date:** 2026-09-09 - **Decided by:** default, not separately decided. Open to reopening.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **A module-level function, not a protocol method** (chosen) | The provider answers *how long will this take*; `step_toward` answers *where is the rider right now*. Two questions, two places. |
| A third method on `TravelTimeProvider` | Each provider moves riders the way it routes them: OSRM along real road geometry, Haversine along a straight line. More faithful, but every provider must then implement movement. |

**Why**

They are only the same question if movement follows the same path the estimate assumed.
Today it does, because both are straight lines. Keeping them separate means the sim's
mover does not change when the estimator does.

**The honest tension:** when OSRM lands, this is the entry most likely to be wrong.
Straight-line movement paired with road-network travel times is a mismatch: the rider's
reported position will not be on any road, and will not be where the ETA implies.
Whether that matters depends on whether anything reads mid-trip positions for more than
display.

**Revisit when:** the OSRM provider is written. Decide then whether movement follows
route geometry. This entry gets superseded, not edited.

---

## 8. Prep starts at order creation, and `arrived_at_restaurant` is logged

**Date:** 2026-09-09 - **Decided by:** inferred rather than asked. Open to reopening.

**Context:** a fixed 12-minute prep time per restaurant. An order is not collectable
until prep is done, so a rider arriving early waits.

**Options considered - when does the prep clock start?**

| Option | Consequence |
| --- | --- |
| **At order creation** (chosen) | `prep_done = created + prep_time`. Kitchen and dispatch run in parallel, so prep overlaps the rider's approach and rider wait is only the part of prep still outstanding on arrival. |
| At assignment | Prep cannot start before a rider exists, so dispatch delay pushes delivery out twice over. Models a kitchen that waits for a courier. |
| At rider arrival | Prep and travel never overlap, so wait is always the full prep time. Worst case, and unrealistic for food. |

**Why creation:** a kitchen starts cooking when the order lands, not when a courier is
found. It also makes the two latencies independent, which is what makes them separable
in the CSV later.

**Options considered - logging the wait**

| Option | Consequence |
| --- | --- |
| **Log `arrived_at_restaurant`** (chosen) | Rider wait is `picked_up - arrived_at_restaurant`, derivable after the fact. One extra column. |
| Log only the five requested timestamps | Rider wait is *not* recoverable. `picked_up = max(arrival, prep_done)`, and `max` is lossy: given `picked_up` alone you cannot tell whether the rider waited or the kitchen did. |

**Why:** the requested metric is not derivable without it. `prep_done` is kept too, even
though it is currently just `created + 12min` and therefore redundant, because it stops
being redundant the moment prep time varies per restaurant.

**Revisit when:** prep time becomes per-restaurant or stochastic, or the kitchen can
reject orders.

---

## Open decisions

Not yet decided. Listed here so they do not get decided by accident.

| Question | Why it matters |
| --- | --- |
| Cost function signature | Whether dispatch calls `cost(seconds, rider)` per candidate and takes the min, or hands the whole candidate list to one function that picks the winner. Decides where ranking logic lives. Owner: Devvrath. |
| Does cost account for prep time? | With a 12-minute prep, riders 3 and 8 minutes out both arrive early and wait, so pure travel time ranks them differently while `max(travel, prep_remaining)` calls them equal and frees the tiebreak for something else. Decides whether dispatch needs prep state passed in at all. |
| Redis key layout | Owner: Devvrath. Must support: cell to rider-id set (for the `SUNION` over a k-ring), rider id to hash, and moving a rider between cell sets on a crossing. Sub-question: does the rider hash store its current cell, so the writer knows which set to `SREM` from without recomputing it? |
| Where shared constants live | Rider speed is needed by both processes: the sim to move riders, the service to estimate. Options are duplicating the constant, a shared `config.py`, or environment variables. Duplicating means the two processes can silently disagree about how fast a rider is. |
| Rider state machine | How many states, and are they a field on the hash or separate sets? `free` / `to_restaurant` / `waiting` / `to_customer` is the minimum the two-leg model implies. A set of free rider ids would make the dispatch filter an intersection instead of N hash reads. |
| Metric definitions | Owner: Devvrath. Which numbers define a good run, computed from the CSV. Needed before stage 1 of the roadmap, since an eval harness with no agreed metric cannot declare a winner. |

---

## 9. Adding `redis-py` and `h3`

**Date:** 2026-10-03 - **Decided by:** Devvrath, after the case for each

**`redis` (redis-py 8.1.0)** - the official Python client for Redis. Opens a TCP
connection, speaks Redis's RESP wire protocol, and exposes one Python method per Redis
command (`r.hset`, `r.sunion`, `r.smembers`).

| Alternative | Why not |
| --- | --- |
| Hand-roll RESP over a raw socket | RESP is a simple protocol, so this is *possible*. But it is a project in itself: framing, type parsing, connection pooling, reconnection, pipelining. All of it plumbing, none of it dispatch. |
| `aioredis` | Merged into redis-py as its async interface, so it is no longer a separate choice. The sync client is correct here because the simulator is deliberately single-threaded. |

**`h3` (4.5.0)** - Python bindings for Uber's hexagonal geospatial index. We use two
functions: `latlng_to_cell` and `grid_disk`.

| Alternative | Why not |
| --- | --- |
| Redis `GEOADD`/`GEOSEARCH` | Genuinely simpler, and would work. Rejected for learning value, and because H3 cells double as an aggregation unit for demand and supply maps later. Logged in PLAN.md as an honest tradeoff, not a dismissal. |
| S2 (Google) | Comparable quality, squares on a projected cube. H3's uniform hexagon adjacency is the better fit for radius-style search, and its Python API is simpler. |
| Write our own grid | Reinventing H3 badly, and spending the project on geometry instead of dispatch. |

**Version note:** h3 4.x renamed the entire 3.x API. Anything written for h3 3.x
(`geo_to_h3`, `k_ring`) will not run. Recorded because it will cost an hour otherwise.

---

## 10. Redis runs on host port 6380, in its own container

**Date:** 2026-10-03 - **Decided by:** Devvrath

**How this surfaced:** the first `docker run` failed silently in a dangerous way. Port
6379 was already bound by `facultyhire-redis-1`, a container from an unrelated project,
so our container was created but never started. A connection test to 6379 answered
`PONG` anyway - from the *other project's* Redis. Had this gone unnoticed, rider state
would have been written into a different project's database, and the first symptom would
have been confusing data rather than an error.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Own container on host port 6380** (chosen) | `-p 6380:6379`. Separate process, separate memory, separate lifecycle. The other project is never touched. Cost: every connection in this repo must say 6380, and anything defaulting to 6379 is silently wrong. |
| Share the existing Redis, use database 1 | Redis has 16 numbered databases, so keys would never collide. No new container. But `FLUSHALL` from either project wipes both, and stopping the facultyhire stack would take this project's state with it. Couples two unrelated projects' lifecycles. |
| Stop the other Redis and take 6379 | Default port, so every tutorial command works unmodified. Breaks the other project until swapped back, and relies on remembering to swap. |

**Why:** isolation is worth one non-default port. The failure mode of the shared option
is data loss caused by work on an unrelated project, which is the kind of coupling that
is invisible until it bites.

**The general lesson:** a successful connection is not proof you reached *your* service.
Port conflicts produce a working connection to the wrong thing. Verifying that a fresh
database is actually empty is what caught this.

**Revisit when:** the project moves to a compose file, where a named service and an
internal network make the host port mostly irrelevant.

---

## 11. Roadmap stage 3 moves to days 6-7 rather than compressing day 5

**Date:** 2026-10-03 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Days 6-7, nothing rushed** (chosen) | Days 1-5 stay as planned. k6 load testing and OpenTelemetry tracing get their own block. Costs 1-2 days beyond the original 5. |
| Trim to tracing only, share day 5 | OpenTelemetry on the service, no k6. Fits inside 5 days but makes day 5 long, and drops load testing entirely. |
| Drop stage 2, promote stage 3 | Day 5 becomes load testing and tracing, batched matching is cut. Rejected: the greedy-versus-matching benchmark is the strongest result in the project, and tracing infrastructure with nothing interesting to observe is a weaker outcome. |

**Why:** the deadline is self-imposed, and the purpose of the project is understanding
rather than delivery. Compressing two unfamiliar technologies into the same day as a
benchmark would produce three things half-learned instead of three things learned.

**Revisit when:** the 5 days are up and the actual pace is known, which is better
evidence than this estimate.

---

## 12. Redis is the single source of truth; the simulator keeps no authoritative fleet in memory

**Date:** 2026-10-07 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Redis is the truth** (chosen) | The simulator holds no authoritative copy. To move a rider it reads the position from Redis, computes the next one, and writes it back. Exactly one record exists, so nothing can disagree with itself. Costs a read *and* a write on the hottest operation in the system, plus a text-to-float conversion on every read. |
| Simulator owns the fleet in memory, writes through to Redis | Movement becomes plain Python arithmetic on real objects: no read, no conversion on the hot path, half the Redis traffic, simpler simulator code. But two copies of every rider exist, and a failed write makes them drift apart silently, leaving the service to decide from a stale world. |

**Why**

In production no single process can hold the fleet in memory, because GPS pings arrive
at many servers and any of them may handle the next one. Redis has to be the
authoritative shared view. Writing the simulator to read back from Redis keeps the data
flow the same shape as the real system, rather than taking a shortcut that only works
because a simulator happens to be one process.

**A precision worth keeping:** in production Redis is *also* a copy. A rider's position
really originates on their phone; Redis holds the most recent ping anyone was told
about. That is exactly why its lack of durability is acceptable there - wipe Redis and
the next round of pings refills it in seconds, because Redis was never the origin of
the fact. "Source of truth" here means authoritative *shared view*, not origin.

**What this gives up, precisely**

Every tick, every moving rider now costs a read plus a write instead of a write alone,
and every read costs a string-to-float conversion. Two consequences follow:

- `state.py` carries more weight, since it is the single place those conversions happen.
- Pipelining (DECISIONS context: the N+1 problem) now matters on the *simulator* side
  too, not only in the dispatch service. A per-tick loop of individual reads would be
  the same N+1 mistake, just in a different process.

**Revisit when:** per-tick Redis traffic becomes the simulator's bottleneck, measured
rather than assumed. The upgrade path is to keep an in-memory write-through cache in the
simulator while leaving Redis authoritative, which is a smaller change than swapping the
ownership model outright.

---

## 13. Four rider states, stored as one `status` field on the rider hash

**Date:** 2026-10-07 - **Decided by:** Devvrath

### Part one: four states, not three

```
free  ->  to_restaurant  ->  waiting_at_restaurant  ->  to_customer  ->  free
```

| Transition | Trigger |
| --- | --- |
| `free` -> `to_restaurant` | Dispatch assigns the order |
| `to_restaurant` -> `waiting_at_restaurant` | Rider reaches the restaurant |
| `waiting_at_restaurant` -> `to_customer` | Simulated clock reaches `prep_done` |
| `to_customer` -> `free` | Rider reaches the customer |

Only `free` riders are dispatch candidates. Only `to_restaurant` and `to_customer`
riders are moved by the mover.

**The option rejected** was dropping `waiting_at_restaurant` and inferring "at the
restaurant" by comparing the rider's position against the target each tick. With the
explicit state, the mover is a lookup on one field. Without it, the mover must redo
geometry every tick to rediscover an arrival that was already known at the moment it
happened. One extra state removes guessing from the hot path.

### Part two: the status field, not a denormalised free-set

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **`status` field on the rider hash** (chosen) | The state lives in exactly one place, so the system cannot disagree with itself. Dispatch fetches all candidates in one pipeline and filters in Python. Measured at 2.643 ms per query. |
| `status` field plus a `riders:free` set | `SINTER` filters server-side, so only free riders are fetched. Measured at 1.881 ms per query - genuinely ~30% faster. But the same fact lives twice, and every transition must update both. One missed update leaves a rider in `riders:free` whose hash says `to_customer`, and dispatch hands that rider a second order. |
| Sets only, membership defines state | No duplication. But "what is rider 7 doing?" requires checking up to four sets, and `HGETALL rider:7` no longer reveals the rider's state, which makes debugging much harder. |

**The measurement, and what it did not settle**

Measured over 300 runs with 20 candidates, 4 of them free:

```
fetch all 20, filter in Python : 2.643 ms
SINTER first, fetch only 4     : 1.881 ms
difference                     : 0.762 ms  (1.52 s over a 2000-order run)
```

Worth recording that this **contradicted the expectation**. The prediction was that
pipelining would make the two approaches roughly equal, since both are one round trip
for the fetch. It did not - server-side filtering still wins by about 30%.

**Why the slower option was chosen anyway**

1. **The win is in the wrong currency.** 1.5 seconds of offline simulation time is
   traded for a permanent obligation to keep two copies of one fact in sync, forever,
   across every code path.
2. **The failure mode is silent and distant.** A drifted free-set does not crash. It
   produces a rider holding two orders, surfacing later as a strange CSV row. A bug that
   lies is worth far more than 1.5 seconds.
3. **It is addable later, not removable later.** `status` on the hash stays
   authoritative in both designs, so the free-set is a pure optimisation that can be
   added once a measurement demands it, with evidence rather than a guess.

**The distinction that decides it:** these dispatch calls are not on a customer's
critical path - they are part of a batch simulation. In a production service with a p99
latency budget, 0.76 ms on every call is real and could well justify the free-set.

**Revisit when:** dispatch latency per call starts to matter, which means either the
candidate pool grows well beyond 20 or the service is put in front of real traffic.

---

## 14. One `config.py`, reading environment variables with defaults

**Date:** 2026-10-07 - **Decided by:** Devvrath

**The failure being prevented:** both processes need the rider speed. If `sim.py` moves
riders at 25 km/h while `dispatch.py` estimates at 20 km/h, everything still runs and
nothing errors - but dispatch ranks riders using a wrong model of the world, and the
Day 5 greedy-versus-matching benchmark compares against a baseline that was broken the
whole time. A bug with no symptom that silently invalidates the results.

### The distinction that decides it

Shared values are two different kinds of thing, and conflating them is the actual
mistake:

| Group | What it is | Where it belongs | Values |
| --- | --- | --- | --- |
| **1. The experiment** | Facts about the world being simulated. Changing one changes what is being measured, so the change should be visible in git. | **In code** | rider speed, H3 resolution, `K`, tick length, prep time |
| **2. The machine** | Facts about where the code happens to be running. Nothing to do with dispatch. | **Outside code** | Redis host and port, service URL |

**Options considered**

| Option | Tradeoff |
| --- | --- |
| Plain `config.py` of constants | Simplest, one file, real Python types. But changing the Redis port means editing code, which treats Group 2 as though it were Group 1. |
| `os.getenv` wherever each value is needed | Fully configurable from outside. Two real problems: every value arrives as a **string** (the same trap as entry 6's string coercion - `os.getenv("H3_RESOLUTION")` is `'8'`, not `8`), and scattered `getenv` calls mean scattered defaults, which is the duplication the decision was meant to eliminate. |
| **`config.py` reading env vars with defaults** (chosen) | One import site for both processes. Group 1 stays plainly in code. Group 2 is overridable without editing anything. The string-to-int conversion happens in exactly one place, which is the same principle that justifies `state.py`. Costs about five lines over the plain version. |

**Why:** it is the only option that respects the Group 1 / Group 2 split. The phrasing
worth keeping: *settings that describe the experiment live in code so changes show up in
git; settings that describe the machine come from the environment.*

**What this gives up:** a little ceremony, and the discipline of remembering which group
a new constant belongs to when adding one. Getting that wrong is the likely future
mistake - putting rider speed behind an env var would make an experiment's parameters
invisible in git history.

**Revisit when:** the two processes are deployed separately, at which point Group 1
values also need a shared source that is not a local file - a config service, or baking
them into a shared artifact.

---

## 15. The Redis key layout and the rider hash schema

**Date:** 2026-10-07 - **Decided by:** Devvrath, except where noted

### The shape

```
dispatch:rider:<id>                  (hash)
    lat          float
    lng          float
    state        free | to_restaurant | waiting_at_restaurant | to_customer
    target_lat   float   - absent when free
    target_lng   float   - absent when free
    order_id     string  - absent when free

dispatch:cell:<h3 cell id>           (set of bare rider ids)
```

### The choices behind it

**A project prefix (`dispatch:`).** Costs a few bytes on every key. Buys the ability to
find or wipe exactly this project's keys, and makes the database legible to someone who
did not write it. Chosen partly because entry 10 already demonstrated the cost of
assuming an instance is yours alone.

**Cell sets hold bare rider ids, not full hash keys.** Full keys would let `SUNION`
output feed straight into `HMGET`, skipping one lookup. Rejected for two reasons: it
bakes the key format - including the prefix - into the stored data, so renaming a key
would require rewriting every set; and the dispatch endpoint returns a rider *id*, so
storing keys would mean converting to keys and then back again. The key is only needed
in the middle of the operation. Store the identity, derive the key.

**The rider's H3 cell is derived, not stored.** To move a rider between cell sets the
writer needs the old cell. Deriving it is `latlng_to_cell(old_lat, old_lng, resolution)`
- one pure function call on data the writer is already holding, because entry 12 means
the simulator reads the old position every tick anyway. Storing it as a field would be
one more thing that can drift from `lat`/`lng`. Note that **entry 12 changed the
economics of this choice**: had the simulator owned state in memory, the old cell would
have been in hand already and the trade would look different.

**No key listing all riders.** Nothing in the dispatch path needs it. Seeding generates
the ids, fleet size lives in `config.py`, and teardown or inspection can use `SCAN`. It
was considered only because it felt tidy, which is not a use case - unused structure
invites someone later to assume it is maintained.

**`keys.py` owns key names; `state.py` owns field names.** `keys.py` is about addressing
(where data lives), `state.py` about contents (what is in it and what type it is).
Knowing a field is called `lat` is inseparable from knowing it is a float, and entry 6's
string-coercion trap puts type knowledge in `state.py`. Splitting them would force two
files to agree about one thing.

**`rider_id` is not a field.** The id is already the key. Storing it again is the same
duplication rejected above.

### Availability, deliberately not built

Devvrath identified a distinction that had not been raised: **what a rider is doing** is
not the same as **whether a rider wants work**. A rider can be `free` - on no delivery -
and still not be a candidate, because they went off shift. Production systems model both
dimensions; an Uber driver is offline, or online-waiting, or online-on-trip.

Not implemented, because no rider in this simulation ever goes off shift. The field
would be `true` for every rider for the whole run, and a field that never varies cannot
be tested and cannot be wrong. The insight is recorded here; the field arrives the day
shifts are modelled.

### Destination and order id live on the hash

**Decided by:** delegated by Devvrath. Open to reopening.

| Option | Tradeoff |
| --- | --- |
| **`target_lat`, `target_lng`, `order_id` on the rider hash** (chosen) | The mover reads one hash and has everything. Keeps entry 12 coherent: a rider in Redis is a *complete* rider. Lets one `HGETALL` answer "what is this rider doing and where is it going", which matters when the movement loop misbehaves. |
| Keep them in simulator memory | Less data in Redis. But a rider's state is then split - position in Redis, destination in Python - so neither place holds a whole rider. That is precisely the problem entry 12 was chosen to avoid, reintroduced indirectly. |
| Both | Rejected first. Duplication feels like insurance but adds a *new* failure mode: the two copies can disagree, with nothing to say which is right. Same shape as the `riders:free` set rejected in entry 13 and the stored cell rejected above. |

**The cost assumption that turned out to be wrong:** more fields looked like more traffic
on the hot path. It is not - the destination only changes on a **state transition**
(assignment, pickup), four writes per order, while the per-tick write still touches only
`lat` and `lng`. And since entry 12 means the rider is read every tick regardless, three
extra fields ride along in the same `HMGET` - the same single round trip, a few more
bytes. Second time in one session that a guess did not survive measurement.

**A nuance worth keeping:** `order_id` is a *pointer*. The order itself, with all its
timestamps, lives in simulator memory and then the CSV. That is not duplication - Redis
holds the link, the simulator holds the order, and the dispatch service never needs the
order at all. Order timestamps are deliberately absent from Redis for the same reason.

**And a clarification that is easy to get wrong:** reading a rider from Redis into a
local variable is *not* keeping two copies. That is ordinary data flow. The problem is
only a copy that **persists across ticks** and starts being treated as authoritative.

**One consequence to implement:** on the transition back to `free`, the three fields must
be `HDEL`ed, not left in place. Otherwise a free rider carries a stale destination and a
completed order id, and the first code path that reads `target_lat` without checking
`state` sends a rider to an address it already visited. `state.py` treats absent as "no
destination".

**Revisit when:** something other than the simulator needs to know a rider's
destination, which would make the split-state option strictly worse than it already is.

---

## 16. Fleet size 75 in a 7 km city, and the difference between reproducible and representative

**Date:** 2026-10-10 - **Decided by:** Devvrath

### How this came up

Seeding 50 riders into an 8 km city was predicted to put about 11 candidates in a `k=2`
ring. The actual run reported **6**. Investigating rather than adjusting:

```
actual area of a k=2 disk  : 14.43 km2
share of a 64 km2 city     : 22.5%
expected candidates        : 11.3 of 50

over 200 different seeds:
   mean 11.1   stdev 2.8   min 5   p10 8   median 11   p90 15   max 18
```

The estimate was right. **Seed 42 simply drew an unusually sparse world** - 6 is near the
bottom of the range, where the worst of 200 seeds was 5.

### The insight worth more than the setting

**Reproducible and representative are different properties, and conflating them is an
evaluation error.**

- Determinism gives **comparability**: greedy and matching face an identical world, so a
  difference between them is real rather than noise.
- It does **not** give **representativeness**: if the frozen world is atypical, every
  absolute number from it is atypical too.

So on Day 5, *"matching cut p90 by 14%"* is a valid claim about this world.
*"Delivery takes 28 minutes"* would be a claim about a world that happens to be
rider-sparse.

**This makes multiple seeds a Day 4 requirement**, not an optional extra: report a
distribution across seeds for absolute metrics, and a paired comparison on identical
seeds for policy differences.

**And the thing deliberately not done:** the seed was not changed to produce a nicer
number. Choosing the seed that flatters the result is cherry-picking, and "how did you
pick that seed?" is a question an interviewer will ask.

### The settings

**Options considered**

| Option | Tradeoff |
| --- | --- |
| Keep 50 riders in 8 km, report the distribution | Honest, and thin rings make dispatch choices *harder*, which is more interesting. Leaves the headline ring count unrepresentative of the mean. |
| Raise `FLEET_SIZE` | Comfortable rings on any seed. Directly reduces contention. |
| Shrink `CITY_SIZE_KM` | Same density effect without more riders. |
| **Both, modestly** (chosen) | `FLEET_SIZE = 75`, `CITY_SIZE_KM = 7.0`. A `k=2` disk is then ~29% of a 49 km2 city. |

**The risk accepted, stated plainly:** fleet size is the knob that controls
**contention**, and contention is what Day 5 depends on. Batched min-cost matching only
beats greedy when free riders are scarce enough that two orders actually compete for
one rider. If free riders are always plentiful, greedy is near-optimal and the benchmark
shows nothing - not because matching is bad, but because the scenario has no conflict in
it. A denser fleet moves in that direction.

Raising the fleet and shrinking the city compounds, so both were applied modestly rather
than at the sizes first discussed.

**Revisit when:** Day 5 shows little or no gap between greedy and matching. The first
thing to check then is not the matching code but whether the scenario has enough
contention to distinguish the two - which means lowering `FLEET_SIZE` or raising the
order rate, and re-running.

---

## 17. Dispatch ranks on travel time to the restaurant, because the exact objective cannot rank differently

**Date:** 2026-10-10 - **Decided by:** Devvrath

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Travel time to the restaurant** (chosen) | The nearest free rider. One number already produced by `travel_times`. |
| `max(travel, prep_remaining)` | The *exact* objective: the customer waits for `max(arrival, prep_done)` plus the second leg, so minimising this minimises delivery time directly. Travel time is only a proxy for it. Requires prep state to be passed into the request, so the service would need to know the clock. |
| Total delivery time, both legs | Identical ranking to travel time alone. The second leg is restaurant-to-customer, which does not depend on which rider is chosen - adding the same constant to every candidate cannot change which one wins. |

**The measurement that settled it.** Run against the live 75-rider fleet with a
restaurant at the city centre:

```
prep time                         : 720 s
K=2 disk reach, 2.37 km at 25 km/h: 341 s

travel times of all 19 candidates : 56 s ... 324 s
option A distinct scores          : 19
option B distinct scores          : 1
```

**Every candidate ties under the exact objective.** No rider inside the searchable area
*can* arrive late, so pickup happens at 720 s whoever is sent. Option B would therefore
make dispatch choose arbitrarily, and the natural tiebreak to add is travel time - which
is option A. The proxy and the exact objective order identically here.

**The sentence this buys:** *"I ranked on travel time, and I checked whether the exact
objective would rank differently. It cannot: my search radius is 341 seconds of travel
against a 720 second prep, so every candidate arrives early and ties."* That is a
stronger answer than having implemented the more sophisticated version.

**When B would start to differ:** a shorter prep time, a much larger `K`, or an order
that has already waited 720+ seconds unassigned.

**Where it lives:** a named function in `dispatch.py`, not a `cost.py`. The function body
is one line returning its argument; a file for that is tidiness, not design (rule 12b).
Extracting it takes two minutes if Day 5 needs a second cost to compare.

**Revisit when:** `PREP_SECONDS` drops below the disk's travel reach, or `K_RING` grows
enough that the far edge of the disk exceeds prep time.

---

## 18. The `/assign` response contract

**Date:** 2026-10-10 - **Decided by:** Devvrath

### No free rider is HTTP 200 with a null id, not an error

| Option | Tradeoff |
| --- | --- |
| **200, `{"rider_id": null}`** (chosen) | The request succeeded; the answer is "nobody". The caller checks for null. |
| 404 Not Found | `/assign` exists - the thing missing is a rider, not the endpoint. |
| 503 Service Unavailable | Implies the service is broken, which it is not. |

**Why:** entry 2 already decided that an order with no rider in range **retries on a
later tick**. That makes an empty result designed behaviour that will happen constantly,
not a failure. Two consequences:

- An error status would force `sim.py` to wrap a routine outcome in exception handling.
- It would corrupt the Day 6-7 observability work: tracing would show a large error rate
  during entirely healthy operation. Teaching your own dashboard to lie is worse than
  the wrong status code.

### The response carries two counts as well as the id

```json
{"rider_id": "r70", "candidates": 19, "free_candidates": 19}
```

Entry 2 named a need this serves: an unassigned order has two different causes with two
different fixes, and they are indistinguishable from outside the service.

| Reading | Means | Fix |
| --- | --- | --- |
| `candidates == 0` | Nobody is nearby at all | `K_RING` or `FLEET_SIZE` is too small |
| `free_candidates == 0` | Riders are nearby but all busy | The fleet is saturated: a load problem, not a geometry one |

Two integers that were already computed, with a named consumer in the Day 4 metrics.
Without them that metric is undiagnosable.

### `K` comes from config, not from the request

`K_RING` is a Group 1 value by entry 14 - it describes **the experiment**, not the
machine. Changing it changes what is being measured, so the change belongs in git rather
than varying silently per request. Sweeping `K=2` against `K=3` on Day 4 means editing
one line and re-running, which is how an experiment parameter should behave.

### Candidate ids are sorted, and ties break on rider id

`SUNION` returns a set, and Python's string hashing is randomised per process, so set
iteration order **changes between runs of the same program**. Left alone, two riders with
identical travel times would be chosen differently on different runs of the same seed.

That would quietly undermine the reproducibility the entire Day 5 benchmark rests on -
and it would be very hard to find, because it only shows up on exact ties. Sorting the
candidate ids and breaking ties on rider id makes a request a pure function of the Redis
state.

**Revisit when:** the service is run as more than one process, where "deterministic given
the Redis state" stops being achievable anyway.

---

## 19. The dispatch service runs on port 8001

**Date:** 2026-10-10 - **Decided by:** forced by a collision. Open to reopening.

Port 8000 on this machine is already serving an unrelated project of Devvrath's
("CivilSpace Audit API"). `uvicorn` failed to bind, logged the error, and exited - while
`curl` kept getting answers, from the other application.

**This is the second time the same class of mistake has cost time**, after entry 10's
Redis port. Both times a connection succeeded and the reply looked plausible.

**The lesson, stated properly this time:** a working connection is not evidence you
reached *your* service. Verify **identity**, not reachability:

| Service | Weak check that lied | Check that works |
| --- | --- | --- |
| Redis | `PING` returned `PONG` | A freshly created database is empty |
| Dispatch | `/docs` returned 200 | `/openapi.json` reports the title `Rider dispatch` |

Checking `/docs` was the specific error: every FastAPI app serves it, so it proves a
FastAPI app is listening and nothing more.

Recorded as a project convention so it is checked rather than remembered.

**Revisit when:** the project moves to a compose file, where service names on an internal
network remove host port collisions entirely - which would also fix entry 10.

---

## 20. The search widens past `K_RING` when, and only when, the disk holds no riders at all

**Date:** 2026-10-11 - **Decided by:** Devvrath. **Amends entry 2** rather than reversing it.

### How this surfaced

The first complete `sim.py` run never finished. It hit the tick ceiling with **one order
pending and zero in flight** - that is, with all 75 riders free and idle, and one order
that could not be assigned to any of them.

Diagnosis against the live fleet:

```
fleet state: 75 riders, 75 free

  restaurant  7  candidates in k=2:  0   nearest rider 2.08 km  <-- UNSERVEABLE
  restaurant 12  candidates in k=2:  0   nearest rider 1.84 km  <-- UNSERVEABLE
  restaurant 15  candidates in k=2:  4   nearest rider 1.84 km
```

### Three sound decisions combining into a hole

| Decision | Contribution |
| --- | --- |
| Entry 2 - fixed `K` | The search cannot reach further |
| Entry 4 - riders go free at the dropoff | Nothing ever repositions them |
| Entry 16's run policy - retry forever | Nothing ever gives up |

Each is defensible alone. Together they produce an order that **can never be served and
never stops trying**, so the drain phase cannot terminate. This was not a coding bug: the
system did exactly what it was specified to do, and the specification had a gap.

**The diagnostic worked as designed.** Entry 18's `candidates` field said `0`, which
distinguishes *"this is geometry"* from *"this is saturation"*. The fleet was not busy; it
was in the wrong places.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Widen only from an empty disk, with a ceiling** (chosen) | Primary search stays the fixed `K_RING`, so the normal path is unchanged and still one SUNION. Every order gets served, so the CSV stays complete and unbiased. |
| Cancel after 15 minutes unassigned | Realistic - real systems refund. But it adds a second outcome every Day 4 metric must handle, and the two sparse restaurants would have had *every* order cancelled, which distorts the run rather than fixing it. |
| Reposition idle riders toward demand | Addresses the root cause and is what real systems do. A new feature with its own policy decisions, well beyond what was needed. |

**Why this does not reopen entry 2.** Entry 2 rejected expanding rings because *the first
non-empty ring is not necessarily the ring containing the nearest rider* - hex-ring number
is not distance order. That objection is about **ranking**. Here the whole disk is still
ranked; only its size changes, and only when the alternative is an order that is never
served. The fallback steps outward to `MAX_K_RING = 5` rather than jumping to a fixed
number, so it stays correct on seeds other than this one.

**Sized by measurement, not guesswork:** both starved restaurants needed `k=3`. In this
7 km city a res-8 cell is 0.737 km2, so the whole city is only ~66 cells - `k=3` is 56%
of it and `k=5` more than all of it. The ceiling exists because past a point there is
nothing further to find. In a real 700 km2 city, `k=3` would be a neighbourhood.

### The correction this forced

`k=2` had been described throughout as "about a 2.4 km radius". **It is not a radius.**

Restaurants 12 and 15 both had their nearest rider at **exactly 1.84 km**: one disk was
empty, the other held four riders. Two reasons:

1. The disk is a **hexagonal region**. 2.37 km is the distance to its furthest corner;
   towards a flat side it is less.
2. The disk is centred on the restaurant's **cell**, not the restaurant, so it is offset
   by up to ~0.53 km depending on where in the cell the restaurant falls.

Corrected in entry 2, `config.py`, PLAN.md and README.md.

### What the first successful run then showed

```
90 orders, all delivered. 522 ticks, 87 simulated minutes, 9.96 s of real time.

delivery time     : median 21.3 min, worst 39.8 min
wait for dispatch : median 6 s, worst 1221 s
rider idle at shop: median 9.5 min
orders that waited because nobody was near : 0
orders that waited because all were busy   : 11
orders that needed the widened fallback    : 1
```

Three findings worth carrying into Day 4:

**Rider idle time at restaurants is ~9.5 minutes of a ~21 minute delivery.** Close to the
pre-run estimate of 620 s. Roughly half of all rider time is spent standing at a
restaurant waiting for food, which is a real consequence of assigning immediately - and
the reason production systems *delay* assignment so the rider arrives as the food does.

**Local saturation exists at 56% global load.** One order waited 1221 s for a rider while
riders elsewhere were idle. Global utilisation says nothing about whether the right
riders are in the right place, which is precisely what batched matching on Day 5 should
improve.

**Entry 17's prediction was confirmed by the data.** That entry noted the exact objective
`max(travel, prep_remaining)` would only differ from plain travel time for *"an order
that has already waited 720+ seconds unassigned"*. Order `o0073` is exactly that case:
assigned at 4050 s with `prep_done` at 3549 s, so the food had been ready for 771 s and
`picked_up` equals `arrived_at_restaurant`. For that one order, travel time really was
the binding constraint.

**Revisit when:** the widened search becomes common rather than rare - that would mean
the fleet distribution, not the search radius, is the real problem. Also worth revisiting
whether the fallback should widen on *saturation* as well as emptiness, which is what
that 1221 s wait argues for.

---

## 21. p90 delivery time is the primary metric, with three guardrails

**Date:** 2026-10-11 - **Decided by:** Devvrath

### Why a primary metric at all

Day 5 has to declare a winner between greedy and batched matching, and that needs one
number. But the three parties in a delivery system want incompatible things - customers
want speed, which costs riders; the company wants fewer riders, which costs speed - so
"is this run good?" is unanswerable until the objective is declared.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **p90 delivery time** (chosen) | Customer-facing, captures the tail where churn happens, and stable enough to mean something at ~90-150 orders. It is also the number batched matching is *supposed* to improve, so it is the honest thing to be judged on. |
| Mean delivery time | Simplest, and in this run it tracked the median closely (21.2 vs 21.3). But silent about the tail: the two 40-minute orders moved it by about half a minute. A policy could improve the mean while worsening the worst experiences and this metric would call it a win. |
| Rider utilisation | A real business metric, and what justifies fleet size. But optimising it pushes toward fewer riders and longer waits - measuring cost efficiency while calling it quality. |
| A weighted composite | Closest to what a business actually optimises, but the weights are invented and a single blended number hides which component moved. That is the opposite of this project's purpose. |

### The guardrails

A primary metric alone invites a policy that wins by cheating. Each guardrail blocks one
specific way of doing that:

| Guardrail | Blocks |
| --- | --- |
| p50 delivery time | Winning on the tail by making everyone slightly worse |
| max dispatch wait | Starving one order to improve the aggregate |
| rider idle-at-restaurant | "Improving" delivery by making riders wait longer instead |

Reported but not judged: utilisation, throughput, riders unused, orders per rider.

**Why p99 is not used:** at 90 orders, p99 is literally the single worst order. It is one
data point wearing a statistic's name, and quoting it would be dishonest. A p99 needs
roughly a thousand samples.

### The window rule

Measured on the first run, rates and utilisation came out differently depending on an
unstated choice:

```
rider utilisation   whole run 27.9%   order window 34.1%
throughput          whole run 62.1/h  order window 90.0/h   configured 120/h
```

The drain phase has no orders arriving **by construction**, so including it in the
denominator drags both down. Neither figure is wrong; the unstated one is useless.

**Rule: every rate and every utilisation figure names its window.** The convention here
is the order window, `0` to `RUN_SECONDS`, because that is the period the configuration
describes.

### Two findings recorded from the first run

**42% of rider busy time is spent standing at a restaurant** - not 42% of the day, 42% of
the time a rider was actually assigned to something. The quantified cost of assigning
immediately rather than timing the pickup.

**22 of 75 riders never received a single order**, while one order waited 1221 s because
the riders *near it* were busy. A third of the fleet idle is entirely compatible with a
customer waiting twenty minutes: global capacity says nothing about local supply. That
pairing is the clearest single argument for what this project is studying.

It also flags the entry 16 risk early: 34% utilisation is a light load, so the Day 5 gap
may be small. If it is, the scenario is the first thing to check, not the algorithm.

**Revisit when:** a run produces enough orders for p99 to be meaningful, at which point
it is worth asking whether the primary should move from p90 to p99.

---

## 22. `/assign` becomes `/assign_batch`, and the policy is an experiment value

**Date:** 2026-10-11 - **Decided by:** Devvrath

### Why the endpoint must change shape

The simulator currently calls `/assign` once per pending order. Within a tick, what stops
two orders being given the same rider is that the simulator writes
`state = to_restaurant` to Redis after each assignment, so the next call no longer sees
that rider as free.

A batching policy decides several orders **in one step**, so it must avoid
double-assigning a rider *inside its own decision*, before anything reaches Redis - and
it cannot use Redis to track that, because the service never writes (entry 1). It has to
hold its own set of commitments for the duration of the batch.

So a one-order-at-a-time endpoint is not merely inconvenient for batching; it
**structurally cannot** express it.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Replace `/assign` with `/assign_batch`** (chosen) | One endpoint, one code path. The simulator always sends a batch, and greedy on a batch of one is exactly current behaviour. The refactor must reproduce the existing CSV byte-for-byte, which is a useful check in itself. |
| Keep both | Nothing existing changes, so today's verification stays valid. But two code paths doing nearly the same thing will drift, and `/assign` would have no caller once the simulator switches - dead code kept for comfort. |
| Keep `/assign`, batch inside the simulator | Least change to the service. Rejected because it moves the dispatch decision out of the dispatch service, so the service would no longer be the dispatcher - which is the architecture this project is demonstrating. |

### Where the policy lives

`config.POLICY`, alongside `K_RING` and `ORDERS_PER_HOUR`. By entry 14 it describes **the
experiment**, so a change belongs in git and a result stays traceable to a commit. A
request field was rejected because the policy would stop being a property of the
experiment, and a CSV would not record which policy produced it. An environment variable
was rejected for the same reason entry 14 gives: that is for machine settings.

### What was verified before touching any of this

Determinism, end to end, which had been claimed since Day 1 and never checked:

```
run 1 md5: e836ef7f03172af1f3d8511aeeeb7e19
run 2 md5: e836ef7f03172af1f3d8511aeeeb7e19
```

Two **separate processes**, byte-identical CSV. The separate-process part is what makes
this meaningful: Python's string hash seed differs per process, so this specifically
validates the `sorted()` on candidate ids from entry 18. Without it, `SUNION` would
iterate differently and ties would break differently between runs.

### Two properties of comparability worth stating

**The worlds diverge, and that is correct.** Once two policies make different choices,
rider positions differ and every later decision faces a different state. That is the
consequence being measured, not a flaw - which means policies are compared on **outcomes
over a whole run**, never decision by decision. "Matching chose better on order 37" is
unanswerable, because by order 37 the two systems inhabit different worlds.

**The order stream is structurally immune to that divergence**, because it is generated
in full before the clock starts and the tick loop uses no randomness at all. Had orders
been drawn lazily inside the loop, two policies consuming different numbers of random
draws would silently receive **different order streams** - comparing chefs who were given
different ingredients, with nothing visible to reveal it.

**Revisit when:** a third policy arrives that needs state carried between batches, which
would make the service stateful and break entry 1's read-only guarantee.

---

## 23. Paired comparison over 20 seeds, and what p90 delivery time can actually detect

**Date:** 2026-10-11 - **Decided by:** Devvrath. **Amends entry 21** rather than replacing it.

### The measurement that prompted this

The same greedy policy, eight different seeds, nothing else changed:

```
  seed  orders   p50 min   p90 min   max min   worst dispatch wait
    40     106      20.4      26.5      33.1        179 s
    41     120      21.4      27.0      30.5        117 s
    42      90      21.3      26.2      39.8       1221 s
    43     118      20.8      26.7      34.1       1052 s
    44     121      21.8      27.6      46.7       1629 s
    45     124      19.8      26.0      30.5        819 s
    46     112      20.1      26.7      31.6        999 s
    47     126      20.2      25.7      29.9        187 s

p90 across seeds: min 25.7  median 26.6  max 27.6  stdev 0.60 min
```

**The hypothesis was wrong.** This was set up expecting p90 to swing wildly between seeds.
It barely moves - 2.3% - even while the order count swings from 90 to 126.

What *does* swing is the extremes:

| | Range | Factor |
| --- | --- | --- |
| p90 delivery | 25.7 - 27.6 min | 1.07x |
| worst delivery | 29.9 - 46.7 min | 1.56x |
| **worst dispatch wait** | 117 - 1629 s | **14x** |

**Consequence for entry 21:** one of its guardrails, max dispatch wait, is itself 14x
unstable. A claim about it from a single run is worthless, so it must be reported across
seeds or not reported at all.

### Why p90 is so stable, and the problem that creates

Decomposing a 26-minute delivery:

| Component | Minutes | Policy-controlled? |
| --- | --- | --- |
| Prep time | 12.0 | No, fixed |
| Leg 2, restaurant to customer | ~9.0 | No, identical for any rider |
| Dispatch wait plus leg 1 | ~5.0 | Partly |

**About 21 of 26 minutes is policy-independent.** That is why the seed barely matters -
and it also means **p90 delivery time is an insensitive instrument for comparing
policies**.

It compounds with entry 17: when a rider arrives before the food is ready, leg 1 does not
affect delivery *at all* - the food waits, not the customer. So choosing a nearer rider
frequently changes nothing downstream.

**What batched matching can actually improve** is dispatch wait, when orders queue because
nearby riders are busy, and rider efficiency. **Not** leg-1 distance, which prep time
mostly absorbs. The expected effect on the headline metric is a few percent, not dramatic.

This decomposition should have been done before choosing the metric in entry 21.

**Options considered**

| Option | Tradeoff |
| --- | --- |
| **Keep p90 delivery, add dispatch-wait percentiles** (chosen) | The customer metric stays the judge: a policy that does not move it has not helped the customer, however clever. p50/p90 dispatch wait is added as a diagnostic, so when the headline moves it is possible to say *which component* moved. |
| Switch primary to p90 dispatch wait | Large effect size, clean signal, measures what the policy controls. But not customer-facing - a big "win" the customer never notices. Easy to attack. |
| Two co-primaries | Fully honest, but provides no rule for when the two disagree, which is exactly when a rule is needed. |

### Paired comparison, not two groups

Comparing *the average of greedy over 20 seeds* against *the average of matching over 20
seeds* carries all the seed-to-seed noise into both numbers.

Pairing instead computes, for each seed, `delta = p90_matching - p90_greedy`, and reports
the **distribution of deltas**. Seed 44 is a hard world - 121 orders, a 1629 s worst wait -
and both policies face that same hard world, so "seed 44 is hard" affects both sides
equally and **cancels out of the difference**. The largest source of variation is removed
for free.

The claim this produces has a shape: *"matching improved p90 on 17 of 20 seeds, median
improvement 0.6 min, and on the three it lost it lost by under 0.2 min"* - which survives
"how do you know that is not noise?" in a way that *"14% better"* does not.

**20 seeds**, roughly 7 minutes for both policies at 10.7 s per run. Enough for a
win/loss count to carry weight and for an interval around the median delta. 8 seeds was
rejected as too weak to detect a few-percent effect against a 0.6 min per-seed standard
deviation; 50 was rejected as slow enough that it would stop being re-run while
iterating, which is when feedback matters most.

**Revisit when:** the matching policy is in place and the observed delta distribution is
known. If the deltas are much tighter than 0.6 min, fewer seeds would do; if they
straddle zero, more are needed.

---

## 24. Entry 23's "p90 is stable" was wrong. Eight seeds was too few.

**Date:** 2026-10-11 - **Decided by:** measurement. **Supersedes entry 23's stability claim.**

Entry 23 concluded, from eight seeds, that p90 delivery time barely moves between seeds -
stdev 0.60 min, a 2.3% spread. Running twenty seeds immediately after the harness was
built:

```
  seed  orders   p90 del   p50 del   p90 disp   max disp   util
    47     126      25.7      20.2          9        187   48.3%
    50     108      24.7      19.6         10        502   38.2%
    52     135      37.2      22.3       1428       2622   43.6%
    60     141      27.1      21.4        261        984   50.5%
    61     131      44.2      22.8       1811       4669   38.1%

  metric                      min   median      max    stdev
  p90 delivery (min)        24.73    26.69    44.20     4.53
  p50 delivery (min)        19.63    20.97    22.79     0.86
  max dispatch wait (s)      9.71   991.18  4669.40  1052.32
  orders                    90.00   120.00   141.00    11.65
```

**The real standard deviation is 4.53 min, not 0.60 - seven times larger.** The eight-seed
sample happened to contain only seeds producing 90-126 orders. At 131-135 orders the
system tips into saturation and p90 jumps to 37-44 minutes.

**This is the second time a small sample produced a confident wrong conclusion in this
project.** The first was seed 42, which turned out to be the minimum of sixty seeds for
both ring density (entry 16) and order count. The pattern is worth naming: *a sample
drawn to demonstrate variance is itself subject to variance.* Eight seeds was chosen
casually for a demo and quietly became the basis of a recorded decision.

### Entry 23's decomposition also needs qualifying

Entry 23 said about 21 of 26 minutes is policy-independent (12 prep, 9 second leg),
leaving ~5 minutes the policy controls, and concluded that p90 delivery is an insensitive
instrument.

That holds for a **median** run. It does not hold where it matters. On seed 61, p90 is
44.2 minutes - the same ~21 minutes of prep and second leg leaves **23 minutes** of
dispatch wait. On the saturated seeds the policy-controlled component **dominates**.

So p90 delivery is a better instrument than entry 23 feared: it is nearly flat on quiet
seeds and highly sensitive on congested ones, which is exactly where a better policy
should help. The expected delta distribution is therefore **bimodal** - near zero on most
seeds, large on a few - and the median delta alone will understate the effect. The
win/loss count and the per-seed table matter more than any single summary number.

### The finding that most supports the project's thesis

| | orders | utilisation | p90 delivery | max dispatch wait |
| --- | --- | --- | --- | --- |
| seed 60 | 141 | **50.5%** | 27.1 min | 984 s |
| seed 61 | 131 | **38.1%** | **44.2 min** | **4669 s** |

Seed 61 carried **fewer orders** and used **less of the fleet**, yet served customers far
worse - a worst-case dispatch wait of 78 minutes against 16.

**Capacity was not the constraint. Location was.** Riders sat idle while orders queued,
because the orders were in places the riders were not. That is the clearest evidence yet
for the thing this simulator exists to study, and it is the case batched matching should
improve: the problem is not having too few riders, it is committing the wrong one.

### Consequences

- The noise floor for a single-run comparison is ~9 min (2 stdev), so a single-run
  policy comparison is worthless. Paired comparison is not a refinement; it is the only
  workable method.
- `max dispatch wait` as a guardrail (entry 21) has stdev 1052 s across seeds. It can
  only ever be reported as a distribution.
- 20 seeds costs 189 s. There is no reason to use fewer.

**Revisit when:** the delta distribution from Day 5 is known. If it is as bimodal as
predicted above, reporting should lead with the per-seed table and the win/loss count
rather than a median.

---

## 25. Matching uses scipy, pure min-cost, with no batching window and no candidate cap

**Date:** 2026-10-11 - **Decided by:** Devvrath, after measuring batch sizes

### Two planned decisions, closed by measurement rather than argument

Before deciding anything, batch sizes were measured - because a batch of one order gives
matching and greedy **identical** answers, and if batches were always size 1 the whole
day would have had no measurable effect.

```
  seed  orders   batches   size 1   size 2+   biggest
    42      90       280      133      147          5
    47     126       134       90       44          3
    52     135       500       21      479         19
    60     141       293       40      253          8
    61     131       780       31      749         25
```

**No batching window.** A 30-60 s window was going to be offered, to force batches to
form. It is unnecessary: real multi-order batches already exist, even on the quiet seed
(147 of 280). Skipping it is also better science - a window would change *two* things at
once, the algorithm and an added delay, leaving any difference unattributable. One change
at a time.

Batches are large because an unassigned order stays pending and retries every tick, so
the queue accumulates during congestion. On seed 61 some orders waited 467 ticks; others
inevitably piled up behind them.

**No candidate cap.** The cost matrix is at most *orders x candidates*, and candidates
cannot exceed the fleet, so it is bounded by 25 x 75. Hungarian is O(n^3): 75^3 is
~422,000 operations, under a millisecond. A cap matters when the candidate pool is
thousands; ours is capped at 75 by the fleet existing (rule 12b).

### The decision the measurement revealed

On seed 61, matching may face 25 pending orders and three free riders. It will pick the
three cheapest pairings - which could be three orders that **just arrived**, leaving an
order that has waited forty minutes still waiting.

**Pure min-cost matching has no concept of fairness.** It would starve the oldest order
indefinitely to save a few hundred metres. This is the Part 1 tension pointing the other
way: greedy is FIFO and inefficient; pure matching is efficient and unfair.

| Option | Tradeoff |
| --- | --- |
| **Pure min-cost, let the guardrail reveal the cost** (chosen) | Travel time is the only cost, same function greedy uses, so the comparison changes exactly one thing. If `max dispatch wait` worsens, that is a measured finding - and entry 21 added that guardrail for precisely this. Ageing can then be a third policy with evidence behind it. |
| Ageing discount on the cost | The standard industry fix and it would likely hold the guardrail. But it changes the algorithm *and* the cost function at once, and introduces an invented weight. |
| Match only among the oldest N | Bounds the unfairness with no new weight, but discards most of the batch on exactly the congested seeds where matching has most to offer. |

### The library

**`scipy.optimize.linear_sum_assignment`** (scipy 1.18.0, pulling numpy 2.4.6).

**What it does:** exact minimum-cost assignment over a rectangular matrix, using
Jonker-Volgenant - a faster variant of Hungarian - in compiled C.

| Alternative | Why not |
| --- | --- |
| Hand-roll Hungarian | No dependency, and more educational. But the risk is asymmetric: the covering-lines step is fiddly, and a subtly wrong implementation does not crash - it returns a plausible, suboptimal assignment. The benchmark would then measure the bug against greedy rather than the algorithm, silently invalidating the project's headline result. |
| Hand-roll, verified against brute force up to 7x7 | The honest middle: keeps the learning and removes most of the risk. Rejected on time. |

**Verified on the Part 1 matrix before being trusted:** `linear_sum_assignment` returned
A<-rider2, B<-rider1 at 1.20 km, matching the brute-force answer exactly. Rectangular
input was confirmed too - 2 orders against 5 riders assigned both orders and left three
riders unused.

**The cost of the dependency, stated honestly:** scipy plus numpy is a large install for
one function. It is justified here because that one function produces the number the
whole project is built to report, and correctness matters more than footprint.

**Revisit when:** `max dispatch wait` degrades enough to need ageing, which would be the
first evidence-backed reason to add it.

---

## 26. Matching lost. The optimiser was right and the objective was wrong.

**Date:** 2026-10-11 - **The headline result of the project.**

### The measurement

Paired, 20 seeds, greedy versus pure min-cost matching, nothing else changed:

```
  seed  orders   greedy  matching  delta    max dispatch wait: greedy -> matching
    52     135     37.2      36.2   -0.9      2622 -> 3546   (+923)
    60     141     27.1      27.3   +0.2       984 -> 1981   (+997)
    61     131     44.2      62.1  +17.9      4669 -> 7232  (+2563)

  PRIMARY p90 delivery (min)     improved  1 / lost  7 / tied 12   median +0.00  worst +17.86
          p50 delivery (min)     improved  5 / lost  3 / tied 12   median +0.00  worst  +0.11
          max dispatch wait (s)  improved  1 / lost 10 / tied  9   median +25.5  worst +2563
          p90 dispatch wait (s)  improved  9 / lost  3 / tied  8   median +0.00  worst  +772
          p50 idle at shop (min) improved  0 / lost  5 / tied 15   median +0.00  worst  +0.33
```

**Matching improved the primary metric on 1 of 20 seeds and degraded it on 7.** On the
worst seed it turned a 44 minute p90 into 62 minutes.

### It is not a bug

The self-check proves matching finds the **exhaustive brute-force optimum** on every test
batch, and that it never assigns fewer orders than greedy. It is minimising total travel
time, correctly and provably.

**Total travel time is simply the wrong thing to minimise here.** Three earlier findings
collide:

| Finding | Consequence |
| --- | --- |
| Entry 17: prep time absorbs most travel | Saving 200 s of travel often changes delivery time by **zero** |
| Entry 25: pure min-cost has no fairness | With 25 orders and 3 riders it takes the three cheapest pairings, which may be three orders that just arrived |
| Entry 23: ~21 of 26 delivery minutes are policy-independent | The savings available are tiny; the delays incurred are not |

So matching spends something valuable - dispatch promptness for the oldest order - to buy
something worthless: travel seconds the customer never experiences. It trades a forty
minute wait for a shorter ride.

**The sentence:** *the optimiser was correct and my objective was wrong. I minimised total
travel time while my metric was the tail of delivery time, and because prep absorbs most
travel, cutting travel buys nothing while the reordering it requires pushes old orders
further back.*

### What it is actually doing: redistributing, not wasting

| | improved | lost |
| --- | --- | --- |
| **p90** dispatch wait | **9** | 3 |
| **max** dispatch wait | 1 | **10** |

Matching improves the *typical* queued order and savages the *worst* one. It takes time
off the middle and dumps it on the tail.

This is exactly the failure mode written down as a hypothetical warning on Day 4
("an optimisation can lower the mean and raise p99 at the same time") - now observed.
That warning is the only reason the guardrails existed to catch it: the primary metric
moved by a median of **+0.00**, which alone would have read as "no significant
difference". The guardrail moved by **+2563 s** on one seed, which is impossible to miss.

### The reversal worth keeping

Part 1 of Day 5 showed FIFO was the *cause* of greedy's inefficiency: serving the oldest
order best is what made the newer one worse.

But FIFO is also implicitly **fair**, and fairness is what protects a tail metric.
Greedy's apparent flaw is load-bearing.

> Greedy is not good because it is clever. It is good because it is fair, and the chosen
> metric rewards fairness.

### The fix this points to, and why it is not a new idea

Entry 17 dismissed `max(travel, prep_remaining)` because, for a **single** order, it
cannot rank riders - every reachable rider arrives before prep finishes, so they all tie.
That was correct.

But in a **batch** it does not need to rank riders; it needs to rank *orders*. An order
already past its prep time has cost `now + travel`, which a nearer rider reduces. An
order not yet past prep has cost `prep_done`, which no rider choice can change. So the
solver would put the good rider where it actually reduces the sum - on the urgent order -
which is the behaviour pure travel time fails to produce.

**The same formula, rejected at the per-order level, is the right one at the batch
level.** Whether to implement it is decision 27.

**Revisit when:** never - this entry records a measured result rather than a choice.

---

## 27. Ageing fixed the starvation. Matching still cannot beat greedy here, and the reason is prep time.

**Date:** 2026-10-11 - **The project's final result.**

### The fix

`cost = travel_seconds - AGEING_WEIGHT * waited_seconds`, weight 1.0, chosen from first
principles rather than tuned: a second of waiting adds a second to delivery for an order
whose food is ready, while a second of travel adds roughly nothing for one still cooking
(entry 17). Tuning the weight against p90 would have been fitting the benchmark.

Two invariances were asserted before measuring anything, because both are provable:

- **Ageing cannot change greedy.** The discount is identical for every rider of a given
  order, so that order's cheapest rider is the same either way. Confirmed by greedy's
  full-run CSV staying byte-identical (`md5 e836ef7f...`), which also proves the
  benchmark baseline was untouched.
- **Ageing cannot change matching while riders outnumber orders.** Every order is
  assigned regardless, and subtracting a constant from a whole row does not change which
  assignment is optimal.

It bites only when riders are scarcer than orders and the solver must choose **which**
orders to serve - a discounted row is cheaper to include. Measured on random matrices:
0 of 2000 assignments changed with riders in surplus, 1955 of 2000 with riders scarce.

### The result, paired over the same 20 seeds

```
                     BEFORE ageing             AFTER ageing
p90 delivery      1 win / 7 loss / 12 tie   1 win / 2 loss / 17 tie
  worst regression        +17.86 min              +0.22 min
max dispatch wait 1 win /10 loss /  9 tie   2 win / 4 loss / 14 tie
  worst regression        +2563 s                  +150 s
seed 61 p90            44.2 -> 62.1            44.2 -> 44.2
seed 61 max wait       4669 -> 7232            4669 -> 4354
```

**Entry 26's diagnosis is confirmed.** Two predictions were written down before the run
and both held: the previously-tied seeds stayed tied, as the row-shift invariance
required, and seed 61's catastrophic regression collapsed to zero. The harm was
starvation, and removing the starvation removed the harm.

### But matching only ties

17 of 20 seeds are now identical, with a median change of `+0.00` on every metric. The
honest conclusion is not "matching is better" and no longer "matching is worse" - it is
**matching is equivalent, and therefore not worth deploying.**

The reason is entry 23's decomposition. Of a 26-minute delivery, roughly 12 minutes is
prep and 9 is the second leg - neither of which any assignment policy can touch. Matching
optimises travel time on the first leg, and entry 17 established that prep time absorbs
it: a rider arriving 200 seconds sooner changes the customer's delivery time by zero.

**There is almost nothing for a better assignment algorithm to win.** Greedy is already
near the ceiling that prep time imposes.

### What this says about where the real lever is

Two measurements from earlier now carry the weight:

- **42% of rider busy time is spent standing at a restaurant** waiting for food. The
  fix is not a better assignment; it is a *later* one - delay assignment so the rider
  arrives as the food does. That converts idle rider time into capacity without touching
  the matching problem at all.
- **Capacity is not the constraint; location is.** Seed 61 carried fewer orders and used
  less of the fleet than seed 60, yet produced a 78-minute worst dispatch wait against
  16. Repositioning idle riders toward demand addresses that; choosing among the riders
  that happen to be nearby does not.

**The sentence this project exists to support:** *"I built the clever algorithm,
benchmarked it properly, and found it was worth nothing in this system - because I had
measured that prep time absorbs the thing it optimises. The lever was delayed assignment
and rider repositioning, not assignment quality."*

That is a more useful finding than a 10% improvement would have been, and it was only
visible because the metric set had guardrails and the comparison was paired.

**Revisit when:** prep time drops, the city grows so travel stops being absorbed, or
delayed assignment is implemented - any of which would make the first leg matter enough
for matching to have something to win.

---

## 28. The ageing weight is a harm dial, not a performance one. The null is *located*.

**Date:** 2026-10-11 - **Supersedes entry 27's choice of W = 1.0, which was a mistake.**

### Why W = 1.0 was wrong

Not a tuning preference - a magnitude error. Waits reach 4669 s while candidate travel
spans 56-324 s, so at W = 1.0 the ageing term was roughly **20 times** the quantity it
was meant to balance against. It swamped travel entirely and matching degenerated into
FIFO, which *is* greedy. That is why 17 of 20 seeds tied exactly: entry 27 was measuring
greedy against a disguised copy of itself.

### The whole curve, 20 paired seeds

```
p90 delivery (min)              max dispatch wait (s)        p90 dispatch wait (s)
   W  better worse tied  worst    better worse tied   worst   better worse tied
0.00       1     7   12  +17.86        1    10    9 +2562.6        9     3    8
0.05       2     7   11   +7.25        1    10    9 +1065.1        8     4    8
0.10       2     7   11   +3.97        2     9    9  +585.9        8     4    8
0.20       3     5   12   +1.57        3     8    9  +585.9        9     3    8
0.35       2     6   12   +0.70        2     7   11  +493.7        7     2   11
0.50       2     4   14   +0.22        1     7   12  +265.9        6     1   13
```

**No weight makes matching beat greedy on the primary metric.** The median p90 delta is
`+0.00` at *every* weight. Reporting the curve rather than its best cell is what makes
that visible - a tuned answer would have quoted W = 0.20 at "3 better, 5 worse", which is
still not a win.

**W is a harm dial.** Raising it monotonically cuts the worst p90 regression from
**+17.86 to +0.22 min** and the worst dispatch-wait regression from **+2563 to +266 s**.
It buys safety, not performance.

### The row that completes the causal chain

`p90 dispatch wait` improves at **every** weight: 9 better / 3 worse at W = 0, still
6 better / 1 worse at W = 0.5.

| Question | Measured answer |
| --- | --- |
| Does matching improve the thing it controls? | **Yes** - p90 dispatch wait, consistently, at every W |
| Does that reach the customer? | **No** - p90 delivery median +0.00 |
| Why not? | Prep absorbs it (entry 17) |

**This is not a null result; it is a *located* null.** The benefit exists and is measured.
The point where it disappears is identified. Matching does its job and the system swallows
the gain before a customer can experience it.

That is a far stronger position than either "no difference" or a tuned win, because the
mechanism is pinned down rather than guessed - and it makes the prep sweep a direct test
of the final link rather than a search for a flattering configuration.

### The weight actually chosen, and how

**W = 0.2**, on a magnitude argument rather than its scoreboard:

```
candidate travel spread (measured) : 268 s
a typical congested wait           : 1000 s
W making the two comparable        : 0.27
```

The swept grid brackets 0.27 with 0.20 and 0.35; 0.20 is taken because it preserves more
travel sensitivity. **Not** chosen because it had the best record - that distinction is
the difference between a sensitivity analysis and fitting the benchmark, and "how did you
pick that weight?" is a question with only one good answer.

**Revisit when:** the prep sweep lands. If lowering prep makes the dispatch-wait
improvement appear in delivery time, the chain above is confirmed end to end. If it does
not, entries 26 and 27 are wrong and need reopening rather than another parameter.

---

## 29. PRE-REGISTRATION: the confirmatory prep test

**Date:** 2026-10-11 - **Written and committed BEFORE the run.** The commit order in git
is the evidence that the test statistic was fixed before the data existed.

### Why this entry exists

An 8-seed pilot sweep was run with its test written into the script in advance. The test
was *"the **median** paired p90 delta becomes monotonically more negative as prep falls"*,
and it **failed**:

```
prep 720 -> +0.00    prep 300 -> +0.00    prep 120 -> +0.01   -> NOT monotonic
```

But the median was a bad statistic and that is a genuine methodological error. With 8
seeds and 2-5 of them tying exactly, the median **cannot move** however large the real
effect is. The same pilot's other columns did trend as predicted:

```
p90 delivery  mean: +0.23 -> +0.04 -> -0.10     win/loss: 1-3 -> 3-3 -> 4-4
p50 delivery  mean: +0.02 -> -0.15 -> -0.23     win/loss: 1-2 -> 4-2 -> 5-0
```

**Reading those after the declared test failed would be outcome switching** - choosing
the statistic that agrees with the hypothesis once the data is visible. So the pilot is
treated as a pilot: it informs the design and is reported, but it decides nothing.

### The confirmatory design, fixed now

| | |
| --- | --- |
| **Hypothesis** | Matching's measured improvement to dispatch wait fails to reach delivery time because prep absorbs first-leg travel (entries 17, 26, 28). If so, reducing prep should make matching's p90 delivery improve relative to greedy. |
| **Seeds** | **62-81. Fresh - never used in any prior run in this project**, so this is a genuine holdout rather than a re-reading of the pilot's seeds. |
| **Conditions** | `PREP_SECONDS` 720 (travel/prep 0.32) and 120 (travel/prep 1.92). Load held at 60% by setting `ORDERS_PER_HOUR` to 120 and 217 respectively, so prep is the only thing varying. |
| **Weight** | `AGEING_WEIGHT = 0.2`, fixed by entry 28's magnitude argument. Not revisited. |
| **Policies** | greedy and matching, paired on each seed. |
| **PRIMARY TEST STATISTIC** | The **mean** paired delta of `p90_delivery_min` (matching minus greedy). The mean, not the median, because the median cannot move under ties - which is the error being corrected. |
| **DECISION RULE** | Supported if **both**: the mean delta at prep=120 is at least **0.10 min more negative** than at prep=720, **and** matching wins more seeds than it loses at prep=120. Otherwise not supported. |
| **Threshold justification** | The pilot showed a shift of 0.33 min. 0.10 is under a third of that - conservative enough not to be passed trivially, achievable if the pilot effect is real. Declared here because a threshold informed by a pilot is only legitimate when stated. |
| **Secondary, reported but not decisive** | p50 delivery, max dispatch wait, p90 dispatch wait. |

### What a failure would mean

If the test is not supported, entries 26-28's explanation does not survive its own test.
The correct response is to **reopen the explanation**, not to try another statistic,
another weight, or another scenario. Matching's dispatch-wait gain would then be failing
to reach delivery time for some reason other than prep absorption, and that reason would
be unknown.

**This entry is deliberately written so it cannot be quietly rewritten afterwards.**

---

## 30. `MAX_K_RING` was wrong, and entry 20's reasoning for it was wrong

**Date:** 2026-10-11 - **Found by the confirmatory run crashing. Amends entry 20.**

### What happened

The pre-registered confirmatory run (entry 29) crashed partway through the `prep=120`
condition:

```
RuntimeError: still running after 1441 ticks (4 pending, 0 in flight)
```

All 75 riders free, four orders unassignable - entry 20's starvation case again, except
this time the fallback could not rescue it.

### The error, which was in the reasoning not the code

Entry 20 set `MAX_K_RING = 5` by comparing **areas**: *"k=5 covers 67 km2, more than the
49 km2 city, so there is nothing further to find."*

**That is invalid.** The disk is centred on the **restaurant**, not the city, so a corner
restaurant's disk lies mostly outside the city. Covering more area than the city says
nothing about reaching across it.

The correct comparison is reach against the worst case - a restaurant in one corner with
every rider in the opposite corner, which is the **diagonal** apart:

```
res-8 cell spacing          0.920 km
MAX_K_RING = 5 reaches      5.13 km
city diagonal (7 km square) 9.90 km     <- not covered
k needed                    11  (10.66 km, 397 cells)
```

At 217 orders/hour riders drift much harder - entry 4 frees them wherever they drop off -
so they can vacate a corner entirely. The default 120 orders/hour never stressed it,
which is why this survived until a scenario changed.

**Fix:** `MAX_K_RING` is now *derived* from `CITY_SIZE_KM` rather than guessed, so it
cannot go stale if the city changes. 397 cells is one `SUNION` over 397 keys, which is
still trivial, and the fallback only runs when a disk is empty.

### Do entries 26-28 survive this?

They were measured under the old ceiling, so this had to be checked rather than assumed.
Re-running greedy on all 20 default seeds with `MAX_K_RING = 11`:

- **Every p90 is identical** to the recorded value at the full precision stored
  (26.159, 27.580, 37.174, 44.200, ...).
- **`orders that ever saw an empty disk: 0`** across all 20 seeds.

The second is the decisive one. The fallback stops at the **first** non-empty k, so a
ceiling that is never reached cannot change behaviour. It was never reached in the
default configuration. **Entries 26-28 stand unchanged.**

*(The verification script first printed "20 of 20 differing", which was a bug in the
script: `benchmark.csv` stores values rounded to three decimals and the comparison used a
1e-9 tolerance against full precision. Recorded here because the wrong verdict was nearly
believed - an over-strict tolerance on rounded data manufactures differences that are not
there.)*

### What this does to the pre-registration

**Nothing.** Entry 29's hypothesis, test statistic and decision rule are untouched - only
broken infrastructure was repaired. Two conditions follow from that, and both are met:

1. The fix applies to **both policies equally**, since the fallback lives in shared code.
2. **Both prep conditions are re-run from scratch** on the fixed code. The `prep=720`
   condition had already completed before the crash, and keeping it would confound the
   comparison with a mid-experiment code change.

**Revisit when:** the city stops being a square, at which point the diagonal is no longer
the worst case and the derivation needs replacing.

---

## 31. RESULT of entry 29: NOT SUPPORTED. The prep-absorption explanation is reopened.

**Date:** 2026-12-18 - **Run exactly as pre-registered**, on the code fixed by entry 30.
`python scenario_sweep.py 20 62 720,120`, 80 runs, 2819 s.

### The pre-registered test

```
    prep   orders/hr   mean p90 delta   better   worse   tied
     720         120       +0.11 min        1       4      15
     120         217       +0.50 min        6      10       4

shift from highest to lowest prep : -0.39 min   (needed >= +0.10)
win/loss at the lowest prep       : 6 / 10      (needed better > worse)
```

**Both conditions fail, and the first fails in the wrong direction.** The hypothesis
predicted matching would improve relative to greedy as prep fell. It got *worse*: from
+0.11 to +0.50 min. The pilot's favourable 0.33 min shift (entry 29) did not replicate
on fresh seeds; it reversed.

### What this means, as entry 29 committed in advance

Entries 26-28 explained matching's null result by prep absorbing first-leg travel. That
explanation **does not survive its own test.** The finding that matching does not beat
greedy here still stands - it was measured, not inferred. What no longer stands is the
*reason*. The reason is now unknown.

Per entry 29, the response is **not** to try another statistic, weight or scenario to
rescue it. None was tried.

### Secondary numbers, reported but deciding nothing

```
                        prep 720                prep 120
p50 delivery       1 better / 2 worse      13 better / 3 worse    mean -0.14 min
max dispatch wait  0 better / 4 worse       1 better / 15 worse   mean +392 s, worst +1706 s
```

**A post-hoc observation, explicitly not a conclusion:** at prep 120 matching improves
the middle (p50, 13-3) while badly degrading the tail (max dispatch wait, 15 worse). That
is the same *redistribution* signature entry 26 diagnosed before ageing was added. One
candidate explanation is that `AGEING_WEIGHT = 0.2`, sized in entry 28 at 120 orders/hour,
is too weak at 217 orders/hour, so starvation returns. This was noticed *after* seeing the
data, so it is a hypothesis for a future pre-registered test, not a finding. Writing it
up as the explanation now would be exactly the outcome switching entry 29 forbids.

### What to say in an interview

"I wrote down the test and the decision rule before running it, the pilot looked
favourable, and the holdout said no. So I can tell you matching doesn't beat greedy in
this setup, and I can tell you my first explanation for why was wrong."

**Revisit when:** someone pre-registers a test of the load-dependent ageing hypothesis
above, on seeds other than 62-81.

---

## 32. Stage 3 is closed: no load test is built, the resume wording changes, tracing is deferred

**Date:** 2026-12-18 - **Decided by:** Devvrath. **Supersedes entry 11's plan for days 6-7.**

### Load testing

| Option | Tradeoff |
| --- | --- |
| A small Python load script using `httpx` | Real throughput and latency numbers with no new tool. Costs an afternoon, plus understanding concurrency well enough to defend the numbers. |
| k6, as PLAN.md named | The industry tool, but a separate install and a JavaScript test script. The most to learn and defend in one day. |
| **Reword the claim, build nothing** (chosen) | Zero work. Gives up any answer to "what throughput did it handle?" |

**Why:** the project closes today. The two-process design is what makes the service
*load-testable*, and that claim is true as it stands. Claiming it *was* load-tested would
not be. So the wording says what was built.

### Tracing

**Deferred** (chosen over adding OpenTelemetry now): it needs at least three new packages
and a collector to view the spans, and it appears in no claim the project makes.

**Gives up:** stage 3 entirely. The honest answer to "did you load-test it?" is "no - the
design isolates the service so it can be, and that's the next thing I'd do."

**Revisit when:** a throughput number is needed. The Python `httpx` script is the
cheapest route, and the service needs no changes to support it.
