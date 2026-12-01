# Routing24 route optimizer — changelog

Version history of the generated `routing24-optimizer` skill content (SKILL.md +
references/*) and `llms.txt`. Generated; do not edit by hand.

## 11.0.0

BREAKING: a feature above the plan of the account is written only after the user said yes to it. `routing24_upsert_stops`, `routing24_upsert_vehicles`, `routing24_plan_settings`, `routing24_sql_update` and `routing24_run_script` refuse a call that sets such a feature (a tag, a sequence, a group, a limit, the route direction preference on a FREE account) and change nothing; the refusal names the feature, the plan it needs, the free optimizations left and the upgrade link, to tell the user. After the yes, repeat the call with the new `use_paid_features` (the feature names of the refusal); one yes covers the feature for the rest of the conversation. A field left out, cleared or sent as it is stored needs no yes. New: `routing24_status` reports `accountPlan` on such an account (the plan, the features above it with their fields, the free optimizations left, the upgrade link), and `paidFeatures.tellUser` on the result of `routing24_reoptimize_plan` is what to tell the user about the features of the plan that are above it; the first `routing24_status` that reports that optimization over carries the same `paidFeatures` once more. Accounts on PRO, on a trial, and use without an account are not affected.

## 10.3.0

New: the route direction preference, a plan setting. `routing24_plan_settings` takes `route_direction`: `depots` (each route works its way from its start depot toward its end depot and does not come back to an area it has left), `farthest_first` (each route drives to its farthest orders first and serves the rest on the way back) or `off`. It is the only way to give routes a direction, it still serves every order, and it needs the STARTER plan. The settings read back with `vehicle_directions`: per vehicle, how its depots lie from start to end ("54 km, south-east") and which values give it a direction; a value that gives no vehicle a direction is refused. `routing24_status` reports `directionBreaks`, the places where a route goes against its direction. New: `routing24_status` reports `ordersInPlan` and `alternativesNotChosenCount` beside `stops`, so the served count reads against the plan: the orders on no route are `unassignedCount` plus the alternatives not chosen (one order per `group` is served). It also reports `changedSincePreviousSolve`: whether the last optimization left another stop order than the one before it (`stopOrder`) and the change in served orders (`servedOrders`). New: a write to `group`, `priority` or a vehicle's `tags` returns `effects`, one sentence per field on what the write does to the plan (`routing24_upsert_*`, `routing24_sql_update`, `routing24_run_script`). Changed: a `sequence_rank` written on a stop with no `sequence_group` is rejected with the reason; it was saved and ignored before. The field descriptions of `group`, `priority`, `required_tags`, vehicle `tags` and `sequence_group` state what the field is not for. The connector instructions ask for the result of a change meant to alter the routes to be read and reported from tool output.

## 10.2.0

New: `routing24_edit_reverse_route` reverses the stop order of one route, the "Reverse route" action of the app's route menu. On a route with reloads each trip is reversed on its own and every reload stays at its position. Every stop of the route becomes user-assigned, and the edit is one undo entry. Corrected: the "Driving the page directly" wrapper passed the arguments to `executeTool` as a JSON string, which Chrome 157 refuses. It now falls back to the arguments object there.

## 10.1.0

New: `routing24_plan_settings` reads or patches the plan's optimization settings as one object: the time budget, the plan-wide "Do not mix" groups, "require all vehicles" and route balancing (working time, driving time, distance or stops; one setting for every vehicle in `workload`, or one per balance group in `workload_groups`). A change takes effect on the next optimization. Vehicles gain `required`, `required_count`, `workload_group` and `max_stops`. `routing24_status` reports the outcome in `workloadBalance`, and each route carries `workload`, `workloadDeviation`, `workloadGroup` and `excessStops`. Changed: `driftFromOptimized.severity` follows coverage, then cost. More unassigned stops or a new problem is at least `degraded`; fewer of either is `improved`; otherwise cost alone decides (over +5% `degraded`, over +15% `severe`, a gain of 1% or more `improved`). Distance and duration decide only when the plan has no cost. Before, any one of cost, distance or duration over the threshold decided, so a cheaper plan with a longer duration read as `degraded`. No field was added or removed. New phase: `routing24_status` reports `interrupted` for an optimization cancelled before its end (`routing24_cancel`), where it reported `done` before; the plan holds the best solution found until then. Poll until `done`, `interrupted` or `error`. `phase` also reports the optimizations the user starts in the app (it read `idle` for those), and `routing24_cancel` stops them. `complete` is described as what it reports: no required stop left unassigned.

## 10.0.0

BREAKING — the address entity leaves the contract: `routing24_list_addresses`, `routing24_upsert_addresses` and `routing24_delete_addresses` are REMOVED. An address is where a stop or depot is: an address list enters the plan as stops (`routing24_upsert_stops` rows with an `id` and the `address`, nothing else), and deleting is deleting the stop or depot — its address stays in the plan's address book (a deleted stop no longer drops its address either). New: `routing24_geocode_addresses`, a probe that checks up to 10 addresses and returns per-row `status` plus the canonical `matched` text without creating anything — the confirm flow the small `routing24_upsert_addresses` batch used to serve; a checked text sent on to `routing24_upsert_stops` is not geocoded again. Also gone: `addresses` from `routing24_open_page` and the `address` kind of `routing24_show_on_map`. The SQL `addresses` table is unchanged.

## 9.2.1

The plans table names Google Maps™ with its trademark symbol, matching the app copy. No tool or contract change.

## 9.2.0

The in-page WebMCP surface is native-only: the bundled polyfill is gone, so the routing24_* tools exist on document.modelContext only where the browser ships WebMCP (on routing24.com that is Chrome 149-156 via Routing24's origin trial; older Chromes expose the same object as navigator.modelContext). A browser without WebMCP has no in-page tools - connect the MCP server instead. Tool names, arguments and results are unchanged on every surface.

## 9.1.0

llms.txt gains a "Key links" section (markdown links to the app, the skill download, the MCP server documentation, support, the blog and this repo), and the URLs it already carried inline are markdown links now. Documentation only: no tool signature or behavior changed.

## 9.0.0

Shelf life changed meaning on plain stops. `max_time_in_vehicle_s` now runs from the serving trip's depot departure, not from `release_time_s`. The previous contract told assistants to always send `release_time_s` alongside it, because an unset release anchored the clock at the start of the planning horizon and made the field unusable; that advice is now wrong and the field works with or without one. `release_time_s` keeps its own meaning as the earliest the goods may leave. Two rejections are gone with it: a stop whose `tw_early_s` fell past `release_time_s` + the bound no longer fails the solve, and a bounded stop no longer conflicts with driver breaks on any vehicle. On a vehicle that reloads, every trip's clock starts at that trip's own departure. No tool signature changed.

## 8.4.0

`routing24_upsert_stops` / `routing24_upsert_depots` rows accept `coordinates: {lat, lng}`. A place you already hold exact coordinates for is pinned to that point and never geocoded, so a batch of vague or foreign-language addresses you have coordinates for no longer depends on the geocoder. A decimal "lat, lng" address literal ("25.19882, 55.27939") does the same thing and always did — it is now documented on the `address` field. With both, the address stays the label; with coordinates alone the label becomes the literal. Input only: no tool returns coordinates, and out-of-range values reject that row alone.

## 8.3.0

`routing24_map_image` now also returns `image_url`: the same frame at full resolution behind a temporary, unauthenticated https link, valid until `image_url_expires_at` (about 30 minutes). Fetch it with plain HTTP and no credentials. That is the only way to put the map into a file you produce (a PDF, a report, a slide) — the MCP image block reaches the conversation and is never written to a code sandbox — and it is the link to hand the user when they want to see the map bigger. The image block itself is now a downscaled preview so the whole result stays inside the host inline-result limit; `mimeType`/`width`/`height`/`bytes` describe the full-resolution frame at the URL. If a fetch is refused with `host_not_allowed`, the sandbox has an egress allowlist that needs `routing24.ai` added. `image_url` is absent when the upload failed; the preview is still there.

## 8.2.0

Multi-unit loads. A plan can declare up to 4 named load units (independent capacity axes: pallets AND kg AND seats). `delivery`/`pickup`/`capacity` accept an array of per-unit entries over the declared unit names — {"delivery":[{"unit":"pallets","value":2},{"unit":"kg","value":300}]} — next to the existing bare number, which stays valid while the plan declares at most one unit. The list tools echo the same shape, the `units` SQL table maps unit names to the per-unit SQL columns (pickup_kg, capacity_seats), and `UpsertResult.unitsDeclared` reports units a batch declared. Unit names may be introduced only while the plan has none; after that an unknown name rejects the row.

## 8.1.0

The connector guidance now names the page that has to be open: https://routing24.com/app. The MCP endpoint is served from a different host than the app, so an assistant holding only the connector URL had nothing to go on and sent users to the endpoint host, which serves the server and never the app — a tab that can never connect. No tool contract changed.

## 8.0.0

BREAKING — the four `routing24_upsert_*` tools apply PARTIALLY. A row the contract rejects no longer discards the batch: the good rows are written and each bad one comes back in the new `UpsertResult.rejected[]` as { row, id?, error }, where `row` is its 0-based index in the array you sent — the only handle that works when the missing field IS the `id`. Re-send just those rows. `added + updated + skipped` now always equals the number of rows sent; `rejected` is capped at 20 entries with `rejectedOmitted` counting the rest, and `applied: false` means nothing at all was written. Everything that previously threw for one row is covered: a missing `id`, a constraint out of range, a row with no address, a stop whose tag is both required and forbidden, a vehicle naming a depot the plan does not have, and a shape error confined to one row. `unresolvedRefs[]` is GONE — a dropped row is now in `rejected`, while a value dropped from a row that DID land is in the new `warnings[]`. Also breaking: `id` is now REQUIRED in the schema for stop, depot and vehicle rows, which it always was in practice. `routing24_upsert_addresses` still returns per-row `rows` for batches of at most 5, now covering the accepted rows only and carrying each row's input index.

## 7.1.0

`routing24_edit_split_route` no longer refuses a split just because the source route's vehicle type is fully committed. Omit `vehicle` and the tail still reuses that type while it has an instance left; when it does not, an UNUSED vehicle is taken instead and named in the new `EditResult.autoPickedVehicle` (`route`, `vehicle`, `insteadOf`) — the tail then runs a different capacity, shift and cost, so report which vehicle it got. The editing-tool `SessionState` gained `unusedVehicles[]` ({ id, count }): the vehicle types with an instance free for a new route, previously derivable only by counting `routing24_list_vehicles` against `routeStats[].vehicleId`. `vehicle_overused` rejections now name those unused vehicles, and when there are none they correct the engine's "add a vehicle to the plan" advice, which cannot help mid-session.

## 7.0.0

BREAKING — the hosted MCP server is now the primary way in. Add https://routing24.ai/mcp as a custom connector (OAuth 2.1) and the `routing24_*` tools arrive natively, with no page scripting. Two preconditions replace the old browser-agent requirement: the user stays signed in, and a https://routing24.com/app tab stays open, because every call executes inside it. The procedure is now stated as tool calls rather than `javascript_tool` expressions, and the connector guidance (sessions, plan scoping, the drift rejection) is spliced from the same source the server returns from `initialize`, so the two cannot disagree. Driving the page over WebMCP still works and moved to its own section, "Driving the page directly", which now owns the getTools/executeTool wrapper. Corrected: earlier versions claimed there is no server API, no API key, and that every tool works anonymously; all three hold on the WebMCP surface only. Why: the skill taught the one path most assistants cannot take — adding a connector is a setting, scripting a page is a capability.

## 6.2.0

Driver breaks are first-class in every read surface. `OptimizeStatus.routeStats[]`, `routing24_route` and the editing-tool `SessionState.routes[]` now carry `breakCount` / `breakDurationS` per route (absent = no breaks — legitimate when total driving stays under the rule trigger), so "which routes have breaks" is answerable from `routing24_status` alone. The SQL surface gained `solution_routes.break_count` / `break_duration_s` and `solution_stops.service_duration_s` (for break rows, the pause length). Docs now spell out the rest semantics: without `service_counts` the driving clock resets ONLY at scheduled break stops — waiting, service and depot reloads never count as a break, however long.

## 6.1.0

Unpriced fleets get a real default objective: when no vehicle prices distance, duration or load-distance, the optimizer now bills 1 per mile (or km, per the plan's display unit) PLUS 1 per hour — previously 1 per yard/metre and nothing for time — so `cost.total` reads roughly as miles(km) + hours instead of raw distance in matrix units. `VehicleEffectiveRates.defaultRates` may now contain `duration` (alongside `distance`/`overtime`), and the unpriced `costModel.note` names the new defaults. Rate quantization is finer too: the engine's fixed-point step is now 1e-6 per wire unit, eliminating the old visible 1.08/hour quantization error — an effective rate now matches the authored one at the 2 decimals these surfaces report. Routes for unpriced plans can change — time now steers the optimization, as the product copy always said.

## 6.0.0

BREAKING — cost objects are self-describing: `SolutionCost` and `RouteCost` are now `{ total, components[] }` (the named `overtime`/`vehicle`/`stop`/`rideOvertime`/`loadDistance` fields are gone). Each `CostComponent` is one addend of `total` — `kind` (`fixed`/`distance`/`duration`/`overtime`/`stop`/`rideOvertime`/`loadDistance`/`other`) + `amount`; `overtime` is its own line now (no longer folded into duration), so lines always sum to `total`. On `routing24_route` every line adds the serving vehicle's effective `rate`, billed `quantity` and `unit` for user-verifiable arithmetic. New `OptimizeStatus.costModel` states the pricing the solve ACTUALLY used per vehicle, engine fallbacks marked in `defaultRates` (with `defaultRate: true` on the affected lines): in particular `priced: false` means no vehicle has any cost rate and `cost.total` is plain travel distance in yards/metres — the ready-to-quote `note` explains it. Why: "what does 43000 mean?" was unanswerable from `{ total, overtime, vehicle }`, and a default rate presented as a configured cost misled users.

## 5.0.0

BREAKING — the surface is coordinate-free: `routing24_geocode` is REMOVED and `lat`/`lng` are gone from every input and output (stop/depot/address rows, list rows, `routing24_route` stops). The `address` string is the only location carrier — geocoding happens internally, rows report `status` (`geocoded`/`ungeocoded`), and a caller holding exact coordinates sends a decimal `"lat, lng"` literal AS the address (it resolves to that exact point and stays the label). Confirm doubtful addresses with `routing24_upsert_addresses`: a batch of at most 5 rows returns per-row `status` + the canonical `matched` text (`UpsertAddressesResult.rows`); known `address`+`area` pairs reuse their stored location and are never re-geocoded. SQL: the coordinate columns and the `viewport` table are gone — use the `status` and `in_viewport` columns, `distance_m(uuid_a, uuid_b)` and `in_polygon(uuid, geojson)` (replacing `haversine_m`). Why: a model-invented coordinate written into an upsert placed a stop 1.2 km off; with no coordinate fields, invented numbers are a schema violation by construction.

## 4.0.0

BREAKING — `routing24_optimize` is REMOVED. Plans are built incrementally: `routing24_new_plan` commits a fresh empty plan (replacing the loaded one; unsaved changes are auto-saved and the app asks the user to confirm when the open plan holds data), the `routing24_upsert_*` tools create the depot/vehicles/stops (geocoding internally, problems reported in `addressDiagnostics`; every row needs a caller-chosen `id`), and `routing24_reoptimize_plan` runs the solve (same fire-and-poll result, `paidFeatures` included). A single opaque 50-stop payload cannot be built in iterations or reviewed; the incremental path can.

## 3.1.0

Stale-session transparency — `routing24_status` gains an optional `dataSync` block reporting per-entity added/removed/changed counts when the plan data changed after the last optimization (the editing tools see the solve-time plan; such changes take effect on the next solve). Vehicle/stop edit rejections against a since-changed plan now say so and name the way out instead of the engine's bare "add a vehicle to the plan".

## 3.0.1

Docs correction — the structural-rejection examples no longer cite non-empty route removal; `routing24_edit_remove_routes` unassigns remaining stops in the same atomic edit, so callers never see `route_not_empty`.

## 3.0.0

BREAKING rename — `routing24_optimize_current` → `routing24_reoptimize_plan`, `routing24_optimize_route` → `routing24_reoptimize_route` (scope in the name); re-optimizing is user-initiated only and confirms when manual edits exist.

## 2.2.0

Status long-poll — while a solve runs, `routing24_status` holds its reply until the solve lands or ~15s pass, so callers loop on it without sleeping between calls. `routing24_optimize` / `routing24_reoptimize_plan` results gain `timeLimitS` (the solver's time budget in seconds).

## 2.1.0

One tool per action, part 2 — `routing24_list_entities` / `routing24_upsert_entities` / `routing24_delete_entities` are REPLACED by per-kind tools (`routing24_list_stops`, `routing24_upsert_vehicles`, `routing24_delete_depots`, …). Each list tool returns ONE row type instead of a `kind`-switched union, and stop/depot rows now carry `area`, which the upsert shape accepts — so a row read out can be written straight back.

## 2.0.0

One tool per action. `routing24_edit` (an ordered batch of a nine-way op union) is REPLACED by nine flat `routing24_edit_*` tools — move_stops, unassign_stops, set_route_vehicle, create_route, remove_routes, split_route, merge_routes, mark_user_assigned, clear_user_assigned — each taking one shape and applying atomically. `remove_routes` unassigns the stops still on those routes in the same atomic edit, so the old empty-then-remove batch is gone. Breaking: callers composing `ops` arrays must move to the named tools.

## 1.3.0

Granular read surface — `routing24_solution` is REMOVED. Read the overview (rollups + economic cost/objective + per-route `routeStats`) from `routing24_status`, one route's ordered stops from `routing24_route` (by 1-based index), and the unassigned reasons (ids, prose diagnostics, insertion quotes) from `routing24_unassigned`. No tool dumps the whole solution.

## 1.2.1

Failure-semantics completions — the solve path drops an unservable bounded pair to `unassigned` (`shelf_life` rows are evaluate/edit-only), a `no_break` stop hosts a break anyway when nothing else can (reported `break_location`), breaks never interrupt a travel leg (over-long leg reports `break_schedule`), and `routing24_solution` documents the break/shelf problem codes.

## 1.2.0

Breaks combine with ride-bounded transfers — the 1.1.0 rejection is gone; break placement avoids the pickup-to-delivery span where it can, and a break placed inside it counts as ride time, priced against the bound and its overtime band.

## 1.1.1

Cold-chain corrections — a plain stop that carries a `pickup` load alongside `max_time_in_vehicle_s` is DROPPED (unassigned, `field_not_applicable`), it does not reject the call; the cost `total` breakdown names its ride-overtime and load-distance addends; the free-tier sentence no longer calls every `cost` field free.

## 1.1.0

Cold chain — product segregation (stop `load_class` + vehicle `no_mix_load_classes`) and shelf life (`max_time_in_vehicle_s`, `max_ride_overtime_s`, vehicle `cost.ride_overtime`), both PRO, with the plain-stop clock pinned at `release_time_s`, the linked-stop ride bound, and its rejection when combined with driver breaks (removed in 1.2.0).

## 1.0.0

First stable release. Docs corrections — undo/redo empty-history shape is `errorCode` (not `error`), the status phase walk includes `saving`, the tool error-code list is complete (derived from the schema), and product limits/break presets are interpolated from the app's own constants.

## 0.6.0

Plans & paid features — the generated tier table, per-field PRO/STARTER markers on OptimizeStop/OptimizeVehicle, and the `paidFeatures` report on `routing24_optimize` (the agent path now spends the same free allowance as the Optimize button and strips locked constraints once it is gone).

## 0.5.0

Driver breaks — per-vehicle break_rules (EU/US presets or custom, splittable, service_counts) + fixed clock-window breaks, carry-in driving allowance (period_driving_limit_s/period_driven_s), stop/depot no_break, and type:"break" stops in `routing24_solution`.

## 0.3.0

driftFromOptimized — every read/edit surface reports how far the plan drifted from the last full solve (user edits included), with a fixed-threshold severity the agent must relay to the user.

## 0.2.0

Manual route editing (`routing24_edit` batches, `routing24_optimize_route`, `routing24_undo`/`redo`), full solver-constraint parity in `routing24_optimize` (site groups, depot windows, force lists, reloads, overtime, max distance), and the problems/waits/session read surface on `routing24_solution`/`status`.

## 0.1.0

The `window.R24Agent` façade was replaced by `routing24_*` WebMCP tools on `document.modelContext` — a breaking contract change.
