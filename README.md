# NavLinkLatch

[配布ZIPをダウンロード](./NavLinkLatch-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**After rebaking a navigation mesh, keep each intended off-mesh connection attached to the right island.**

日本語（配布ZIP内: `README.ja.md`） · MIT · Local Python 3; Godot 4.8 for actual path verification. ReportLab is needed only for the overview PDF and full release replay.

A changed polygon outline can make a Godot NavigationLink2D disconnect, or silently switch to a different island. Increasing the map's link connection radius may also wake deliberately dormant links. NavLinkLatch plans a bounded set of endpoint nudges and a reusable pool of map radius settings while honoring the original route intent, one-way direction, optional entry/exit snap locks, and explicit endpoint movement budgets. It refuses infeasible plans.

## Try it
```sh
python3 navlink_latch.py examples/main.json -o my-plan.json
python3 project_export.py examples/main.json my-proof-project
godot --headless --path my-proof-project --audio-driver Dummy --rendering-method gl_compatibility --quit-after 1200 -- --report=/absolute/path/my-native-report.json
```
Use a new output path/directory. The CLI prints summary counts; the plan contains candidate radii, original and naive attachments, repaired exact coordinates and squared distance evidence. The exported project includes editable NavigationRegion2D, NavigationPolygon and NavigationLink2D scene nodes for every original, rebaked-without-repair and repaired map. In the editor, open the project and press F5 for a schematic preview of the first repaired map. The packaged `results/*-project/` folders are ready-to-open examples.

For headless verification, Godot must print NAVLINK_NATIVE_OK, with no SCRIPT ERROR or ERROR, and a complete report. A report or success marker alone is insufficient if errors occurred. See `tests/verify_release.sh` for the checked entry point. F5 dry-start was verified in headless mode, not visually.

The radius is a **map setting**, not a link or NavigationPolygon property. Each scene carries radius metadata; the proof harness applies the exact map setting. When transferring a repaired scene to a game, set the actual navigation map radius (for example, NavigationServer2D.map_set_link_connection_radius(map_rid, chosen_radius)), keep region edge auto-connections disabled for this scope, and ensure the regions and links share that map. Multiple simultaneous scenes requiring different radii need separate maps. The individual .tscn nodes without the harness do not set a map radius. A NavigationLink adds a pathfinding connection; game code still implements actual traversal, teleport, elevator, ladder, or animation.

## Input schema (strict JSON)
- Root: version=1; radii: strictly increasing 1–12 distinct integer candidates in 1..32; maps: 1–8.
- Map: id; original_radius integer 1..32; regions: 2–8; links: 1–12.
- Region: id; before/after: [xmin,ymin,xmax,ymax], integer world coordinates -1024..1024. Each width/height >=4. Every pair must have an axis gap >=2 before and after. One convex axis-aligned rectangle polygon per region, no local transform. Region/link IDs unique within each map; IDs ASCII letter then letters/digits/underscore, <=28 characters.
- Link: id, start/end integer [x,y], source/target desired directed region IDs (different), bidirectional Boolean, start_budget/end_budget integer Manhattan radius 0..5, lock_start_snap/lock_end_snap Boolean. Both IDs null means deliberately **unattached**: at least one endpoint must be outside every candidate region's strict search radius; snap locks must be false. This is not equivalent to setting enabled=false. Both endpoints remain enabled as Nodes. Edit disks must be disjoint.
- A snap lock preserves the original nearest point on its declared region. Budget 0 preserves the authored endpoint coordinate. These are different: an unmoved exterior endpoint may snap to a changed boundary. Original map/geometry must actually satisfy the specified intended endpoints, before any optimization. Equidistant distinct regions cannot certify a connected intent.

## Exact model
For integer point p and rectangle R, the projected coordinate independently clamps x and y to the rectangle bounds. Squared distance is exact integer arithmetic. Only candidates with d² < radius² qualify (strict, not <= in the pinned Godot 4.8 code). The closest qualifying region is required to be unique for a protected attached endpoint. Ties are exposed, not resolved by guessed region order. Both ends have to qualify for a link to make a connection. If either end has no qualifying region, unconnected intent is safe regardless of the other end's ambiguity.

Enumerate every integer offset in each endpoint's Manhattan disk, with the coordinate limit. For a fixed map radius, connected endpoint constraints are independent; for explicitly unconnected links, evaluate the two alternatives (start has no attachment or end has no attachment), choose the best feasible pair. Since edit disks do not overlap, chosen endpoints cannot coincide. Links do not compete for capacity in the scope. For each map/radius, independently minimize changed endpoints, then total Manhattan movement, then coordinate order. Enumerate subsets of radius candidates in increasing count until every map is covered; optimize over all minimum-size covers. The overall lexicographic objective is:
1. Fewest different radius presets across all maps.
2. Fewest edited endpoints.
3. Minimum total Manhattan coordinate movement.
4. Lexicographically smallest radius vector in declared map order and endpoint coordinates as deterministic tie break.

This objective can deliberately prefer one common radius over fewer coordinate edits; the declared budgets and snap locks control editorial constraints. Optimality is restricted to listed radii and integer edit disks, not arbitrary real geometry or route-cost optimality.

## Native verification
Actual Godot 4.8.0-style engine version string in receipt: 4.8.stable.official (commit-prefix 6b1d9928d). Each generated PackedScene is loaded into a separate synchronized map, fixed cell size 1 and edge auto-connections disabled, all layers 1. Every link is isolated via enable flags: query each ordered distinct region-center pair, require target reached, actual link resource RID and LINK metadata, and both snapped points when the cross-region route exists (tolerance 0.001). If an original/repaired/naive attachment prediction is tied, allowed outcomes are the set of nearest candidate choices; no choice asserted stable. A self-attachment produces no cross-region edge; native reachability alone does not distinguish a same-region link from an unconnected link. The tool predicts those separately via geometry. Then restore all links, query the full network, and compare reachability with transitive closure of the observed isolated edges. The queried path may be partial for inaccessible targets; a nonempty path is not success.
All 21 scenes, 48 link instances, 366 path queries passed. See RESULTS.md and receipts.

## Scope and limitations
Generator for explicitly declared rectangular navigation layouts, not an automatic existing scene parser or a geometry baker. Actual mesh, shape and coordinate units differ in production. Arbitrary polygon geometry/overlap, transforms, region auto-connections, multiple navigation layers, filtered query regions, agent size/avoidance, obstacles, dynamic updates, cost/shortest-route preservation, body animation or physical safety are outside scope. No GUI interaction/render verification, other versions, or real assets. Snapping/connected pathfinding does not establish that physical traversal is possible. Source/repaired model assumes all nodes enabled and same map/layers. Ties in the naive baseline may pick a different valid region on another run.

## Official references
- [Using NavigationLinks](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationlinks.html)
- [NavigationLink2D (4.8)](https://docs.godotengine.org/en/4.8/classes/class_navigationlink2d.html)
- [NavigationPathQueryParameters2D (4.8)](https://docs.godotengine.org/en/4.8/classes/class_navigationpathqueryparameters2d.html)
- [NavigationPathQueryResult2D](https://docs.godotengine.org/en/stable/classes/class_navigationpathqueryresult2d.html)
- [Pinned map builder source: endpoint selection and directional connection](https://github.com/godotengine/godot/blob/6b1d9928d/modules/navigation_2d/2d/nav_map_builder_2d.cpp#L244-L350)
The model and generated examples are independently authored; no engine source copied.

## Reproduction
`bash tests/verify_release.sh /absolute/new-directory` executes the independent oracle, real CLI, regenerates projects, loads archived and regenerated Godot scenes, checks native reports, dry-starts the preview, and regenerates PDF. No network is used.
