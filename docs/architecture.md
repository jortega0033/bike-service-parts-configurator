# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `bike_service_parts_configurator/server.py` | BC-01 | Loopback entry point and static resource allowlist. |
| `bike_service_parts_configurator/catalog.py` | BC-01 | Define catalog roles, options and pair rules. |
| `bike_service_parts_configurator/constraints.py` | BC-02 | Propagate role compatibility. |
| `bike_service_parts_configurator/search.py` | BC-03 | Solve exact kits and prove conflicts. |
| `bike_service_parts_configurator/oracle.py` | BC-04 | Compare an exhaustive catalog reference. |
| `bike_service_parts_configurator/browser.py` | BC-05 | Build kit and conflict review screens. |
| `bike_service_parts_configurator/verification.py` | BC-06 | Connect offline replay and quote export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
