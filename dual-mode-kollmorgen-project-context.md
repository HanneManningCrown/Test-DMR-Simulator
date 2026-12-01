# DualMode Kollmorgen — Project Context & Logic

**Status:** Working reference; update as decisions and implementation evidence change  
**Updated:** 2026-12-01  
**Coverage:** User-provided project report, the DMR Linear User Journeys FigJam page, and the related FigJam material already discussed in this chat. This is not a complete audit of every project page or linked source.

> **Use this document as context, not as an operating procedure or a declaration of shipped behavior.** The source material mixes research findings, historical concepts, design proposals, engineering feedback, and release annotations. Those categories are called out separately wherever possible.

## 1. Project at a glance

DualMode Kollmorgen is Crown’s assessment and adaptation of Kollmorgen’s automation interface for DualMode R (**T2461**) and DualMode T (**T2494**). The project asks whether the supplier interface meets user needs, which Crown-specific changes add value, and whether those changes are technically and commercially worthwhile. It is not simply a visual reskin.

The experience spans autonomous and manual work, order creation and assignment, truck and automation displays, fleet-management software, physical controls, recovery, energy management, and signals visible to people near the truck. A recurring strategic question is whether a separate automation display is transitional, or whether its information should eventually move to the Crown 6500 display.

The DMR Linear User Journeys page is primarily a discovery and workflow record. It maps ordinary work alongside exceptions and site-specific possibilities; many nodes are sketches or questions rather than approved requirements.

## 2. Users and system surfaces

### Users represented

- On-truck/manual operators and station workers
- AGV specialists and remote/floor monitors
- Service technicians, maintenance, and engineering staff

Their permissions and information needs differ. For example, Service Mode is for elevated calibration/parameterization access; Maintenance Mode means the vehicle has been removed from the system for service.

### Connected surfaces and systems

| Surface/system | Role represented in the material |
|---|---|
| Automation display | Automation state, orders, diagnostics, and recovery guidance |
| Base-truck display | Login, truck events, and some truck-level actions |
| Physical controls | Off/Manual/Auto key selection; Pause, Reset, and Go |
| Lights and audible signals | Communicate state, movement, or required attention externally |
| C-Way / System Manager NG (SMNG) | Order, traffic, vehicle, and system-management context |
| InfoLink / automation monitor | Remote monitoring and notifications |
| WMS and middleware | Work source and order data; middleware may add information such as rack depth |

PLC, VCM/CVC, CAN bus, safety scanners, operator-presence sensing, badge/PIN login, and Power BI also appear in the project material. The core UX dependency is that these surfaces agree on the truck’s state, why it stopped, what work it was doing, and what the person should do next.

## 3. Shared language and state model

The material repeatedly distinguishes concepts that can otherwise be mistaken for one another:

- **Mode:** Manual / Auto / Key Off.
- **Status:** Available / Working / Paused / Blocked / Unknown.
- **Order source:** Local / Master. **Local TM** refers to local ordering with traffic-manager awareness.
- **Event vs. warning:** an Event stops the truck; a Warning does not require a stop.
- **Position Known vs. In System:** Position Known means navigation knows the truck’s position; In System means it is inserted into the layout and requires Position Known.
- **Order / task / stop:** related but not interchangeable. The truck’s Order Queue contains stops; the C-Way Order Buffer contains orders.
- **Node → Point:** the project’s terminology work favors “Point.”

The primary navigation repeated in reviewed designs is **Home · Menu · Order · Diag**. Home communicates operating status, stop information, position/destination, and event messages; Menu contains functions such as positioning, initialization, local orders, service, calibration, tests, safety information, and I/O status; Order manages work; Diag provides diagnostic and recovery information. Exact menus vary across versions.

## 4. Ordinary operation and order logic

### Centrally assigned work

The DMR journey material sketches this server-order path:

1. WMS work passes through middleware, which may enrich it with information such as Z-axis/rack-depth data.
2. SMNG/InfoLink updates the order queue and assigns work using factors shown in the draft: priority, proximity, zoning logic, and order age.
3. The material says a DMR can have one active order at a time; the specialist may review the queue while trucks receive updated work.
4. The truck travels to the pickup/drop-off location, performs the load operation, reports status, and receives subsequent work.

This is a journey concept, not a fully verified description of the current production algorithm.

### Local orders and stops

Earlier DMR notes ask whether manual orders should be created on the truck, in C-Way, or both. Candidate uses include moving empty pallets, charging, sending a truck to maintenance, and hospital drops. The notes also say manual tasking is uncommon at some sites because work is usually assigned automatically. Treat the choice of entry point and the exact behavior as open unless a later approved spec or implementation confirms it.

The reviewed Order designs distinguish editing a planned queue from canceling active system work:

- Add a station/stop; arrange stops; remove one stop; clear the local queue; optionally repeat.
- **Clear Order Queue** is not the same action as **Cancel Order in System**.
- The source material does not settle every rule for editing while work is executing, repeat-count behavior, or confirmation requirements.

Keep the useful mental model **order → tasks/actions → station visits or stops**, while allowing the meanings to vary by truck and system.

## 5. Journey and exception map

The [DMR Linear User Journeys page](https://www.figma.com/board/GB3iLiEby8Zmq3f31IygRa/DualMode-Kollmorgen-jam?node-id=9412-46130) combines normal operation, recovery scenarios, charging, customer/site findings, and older concepts. Its design goals include organizing pain points and opportunities, showing site differences, and emphasizing how users move across the touchpoints in the Gen 2 solution.

### Entering Auto and resuming work

Flows generally show manual positioning, selecting Auto, confirming readiness, leaving the operating position where required, then Reset/Go and insertion into the automation layout. Some sketches show a recovery returning through Auto Insert, a review/Go step, a movement warning, travel, and status updates. Successful insertion leading directly to order generation is raised as a question, not a settled behavior. A five-meter auto-insert note also needs engineering confirmation.

### Recovery families represented

The DMR page covers inventory location empty/load not sensed; barcode damage or unreadable scans; wrong loads and LPN mismatch; obstacles; out-of-position; aisle lockout/unlock; fork-camera and speed-drop cases; adjacent-load interference; and maintenance/abandoned-cart scenarios.

Barcode and wrong-load sketches explore several different recovery strategies: automatic retries; show intended and actual LPNs; rescan; print and apply a replacement label; manually enter/scan an LPN; override or cancel/requeue; or perform a manual/automatic “dig out” for double-deep loads. Some versions take a load to a hospital drop. These are alternatives, not one consolidated recovery specification.

The central recovery principles emerging from the research are:

- Prefer reliable automatic recovery over switching to Manual when possible; manual load handling can leave the load misaligned and create future failures.
- Show what the truck was doing (pick, drop, travel), the event, load presence, relevant order/LPN data, and practical next steps.
- Make Retry, Resume, Override, and Cancel meanings explicit. “Resume” can be unsafe or confusing if the condition is still active or a step would be skipped.
- Give specialists useful event/location/context before they reach the truck; a portable live map and targeted notifications are recurring opportunities.
- For some errors, error-in-place avoids extra moves or congestion; for others, a hospital drop or maintenance destination may be preferable. This is site- and event-dependent.

Several paths return to Auto Insert and then continue/reassign work. Whether the original order remains valid, is canceled, or is requeued depends on the event and is not universally resolved in the sketches.

### Charging and refueling

The page explores Li-ion opportunity charging (automatic and plug-in variants) and scheduled hydrogen refueling. Opportunity-charge sketches include a 15-minute minimum that may be configurable, and ask whether the truck may accept/execute an order automatically or needs specialist action/Go. Scheduled H2 sketches include parking, key/mode changes, connecting equipment, refueling, and returning to a start point; fuel-level feedback and handoffs between the truck and automation display are open questions.

Do not conflate these older explorations with later engineering feedback in the supplied report: at critical energy, the truck proceeds to the next station, additional work is restricted except charging, existing point-to-point stops are not automatically deleted, and the operator decides whether to remove, finish, or cancel them. The report explicitly contrasts that with older concepts that cleared destinations when a charge order was accepted.

### External communication

The project coordinates screen state with tower/perimeter lights, audio, and operator action: manual/off, paused, ready, traffic wait, travel/turning/about-to-move, low/critical energy, obstacle/E-stop, recovery, and self-test are examples. A documented note calls for a warning signal two seconds before movement after a safeguard clears; verify safety-related timing and sequences with the responsible engineering source before treating them as current procedure.

## 6. Design principles and implementation constraints

Recurring UX principles include clear, non-engineering language; visible event context; consistent navigation and titles; adequate touch targets; grouped/numbered recovery steps; separation of destructive actions; and avoiding on-screen green toggles that could be confused with physical Go.

The handoff is described as asset-driven: Design exports graphics/assets; Engineering imports them into Display Application Designer and adds live identifiers, controls, and behavior; assets move through SharePoint. This can create drift between static design examples and the live interface. The source notes constraints such as supplier UI elements that are difficult to customize, menus that may not reflow when options are hidden, variable-length messages competing with graphics, and inconsistent sizing/backgrounds after export.

## 7. Research signals, unresolved questions, and risks

### Repeated research signals

- Reduce preventable manual intervention, improve calibration visibility, and improve incoming-load quality.
- Give specialists plain-language, actionable recovery guidance and enough context to prepare before arriving.
- Show the truck’s location, time, alignment, congestion, order, and relevant load data remotely where feasible.
- Improve notifications without creating nuisance alarms (for example, alarms that sound at a charger when no specialist is nearby).
- Make order prioritization, batching, staging/P&D, zones, and site-specific constraints explicit.
- Distinguish customer/WMS-originated issues from truck performance in reporting.

### Open questions to keep visible

- Is the separate automation display transitional to the 6500 display?
- Which workflows are common/high-probability for the first truck/release, and which are site-specific?
- Where should manual ordering live; how do local orders interact with server orders and the WMS?
- What are the authoritative retry/resume/override/cancel and event-specific recovery rules?
- How should partial orders, hospital drops, order reassignment, and post-recovery continuation affect system state?
- What should happen after Auto Insert or after a drop-off when no valid next order exists?
- How are charging thresholds, charge completion, order acceptance, and required specialist actions configured?
- Which systems own state, user notification, light/audio behavior, and customer configuration?
- Which design annotations and “release” labels correspond to implemented behavior?

### Main project risk

Version ambiguity is the largest coordination risk: research, historical alternatives, proposals, engineering feedback, and partial-release labels coexist. Do not infer implementation or approval from a mockup, a “DONE” marker, or the presence of a sequence in a journey map.

## 8. Timeline and confidence

The supplied report describes exploration, convergence on Crown conventions and clearer workflows, then implementation refinement and engineering handoff. Dated artifacts include v1 finalization/assets in June 2026, recovery updates/catalogs in July–August, and header-state changes in September. The DMR page also contains customer research notes (including 2025 and 2026 findings), a November 10, 2026 discussion about prioritizing common core workflows and first-release scope, and a development timeline with phases extending into 2027–2028.

These are evidence of project evolution and planning, not confirmation of current scope or shipment dates. Safety/operating sequences, site-specific requirements, and implementation status require confirmation from current engineering/product owners.

## 9. Sources and coverage limits

1. **User-provided “DualMode Kollmorgen — Project Context Report”** in this chat. Its author reports reviewing 12 pages and inventoried additional pages; this document uses that report as supplied and does not independently re-review those 12 pages.
2. **DMR Linear User Journeys FigJam page:** [open page](https://www.figma.com/board/GB3iLiEby8Zmq3f31IygRa/DualMode-Kollmorgen-jam?node-id=9412-46130). Read for its workflow structure, recovery branches, research notes, design goals, and open questions.
3. **Related manual-command FigJam material:** [open node](https://www.figma.com/board/GB3iLiEby8Zmq3f31IygRa/DualMode-Kollmorgen-jam?node-id=11206-108422). This includes a separate proposed manual-command flow; its content should not be assumed to replace or resolve the older DMR journey explorations.

Linked SharePoint documents and the other pages in the Figma file were not independently reviewed for this document. When updating it, record the source and date, classify new material as **requirement**, **engineering feedback**, **proposal**, **historical research**, or **unresolved**, and note any superseded/conflicting behavior rather than silently merging it.

## 10. Simulator — initial visual brief

**User-defined scope:** the simulator’s main components are the warehouse, a specialist, lift trucks, and loads. The specialist is a visible, player-controlled character moved with WASD. The current view is third-person, with a high-angle follow camera that can be orbited by dragging. A simple warehouse view runs alongside a separate interface screen.

### Warehouse layout from the supplied references

- Use the supplied MEI Site Map (MVS) as a layout reference, not a dimensionally accurate facility plan.
- Show warehouse zones/aisles with rack rows. Every rack should visibly have **three levels**.
- Make the clear spaces between rack faces about four pallet widths (approximately 2.68 scene units). The racks are double-deep, with two parallel pallet positions on each side of an aisle. The current layout uses 8.04-unit zone spacing and rack banks offset 1.675 units from each zone center, preserving that approximate clearance between aisles and adjacent zone banks.
- Mark the yellow charging area at the lower-left side of the reference map; the image shows four charging positions.
- Include the parking grids at the upper-left.
- At the end of each row/zone, show four receiving/inbound or staging slots. Filled squares mean occupied by a load; outlined/blank squares mean available.
- Keep the 3D rendering simple and readable; detailed warehouse CAD geometry is not needed for this first visual pass.

### Lift trucks, people, loads, and audio

- Render **two** lift trucks for the first pass, using the supplied lowered and raised truck views as shape references.
- Include the two visible red lamps near the upper left/right corners of the truck’s overhead guard/cab in the raised reference. Treat their exact color, function, and placement as a visual reference pending confirmation.
- Show the specialist as a visible character. WASD moves the character relative to the camera; dragging the pointer orbits the high-angle follow camera around them.
- Match the supplied stylized operator reference: rounded pale-yellow body, green helmet, and a cross marking. Keep the torso and legs slim, with arms down by the sides; animate a subtle arm-and-leg swing while walking.
- Scale the operator to approximately three-quarters the total height of the fully lowered reach truck in the simulator.
- Include visible pallet/load objects.
- Keep each load consistent with the reach truck’s carried load: a 0.58 × 0.62 × 0.68 scene-unit cargo body on a 0.67 × 0.10 × 0.78 pallet. These are prototype proportions, not confirmed real-world dimensions.
- The FigJam contains sound cues such as **Error Tone**, **Positive Tone**, **Travel Tone**, and **About to Move alert**. Reserve these for later behavior; the first pass is static and must not play sounds.
- No truck movement, pick/drop interaction, order logic, or audio playback is in scope yet. The operator has basic warehouse-boundary and rack/truck collision.

### Current prototype boundary

The accompanying `index.html` is a self-contained WebGL third-person warehouse blockout beside a specialist interface mockup. Racks are double-deep: each rack bank contains two pallet positions in parallel, with four-pallet-width clear aisles. The visible, rounded operator has a green cross-marked helmet, a simple walking gait controlled by WASD, and is scaled to about three-quarters of the fully lowered truck’s total height; the high-angle camera follows and can be orbited by dragging. Basic collision prevents walking through racks, trucks, or warehouse boundaries. Near the charging truck, the operator can press P to unplug it and O to enter; W/S drive it and A/D steer it. Environment objects, occupancy, and truck status remain illustrative rather than live or validated facility data; automated truck behavior, load handling, and sound cues are not implemented.
