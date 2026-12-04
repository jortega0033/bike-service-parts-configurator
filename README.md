# Bike Service Parts Configurator

Independent bike shop parts quote configuration. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8872/ in Chrome.

    python -m bike_service_parts_configurator serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline constraint solver for entered shop catalogs, exact compatible configurations and minimal conflicting requirement sets. Extend it to versioned compatibility tables and larger product groups.

**Score.** Count wrong optimums, invalid configurations and nonminimal conflict explanations against independent exhaustive references. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find the lowest-cost compatible kit and explain impossible choices. Match cost and feasibility on 280 exhaustive small catalogs. The worked kit chooses F1 and W1 for 290 cents. | 81 | [#1](https://github.com/jortega0033/bike-service-parts-configurator/issues/1) |
| 2 | More than two-role rules. Sixty grouped constraints match an independent enumerator. | 88 | [#9](https://github.com/jortega0033/bike-service-parts-configurator/issues/9) |
| 3 | Versioned compatibility catalogs. Eighty old quotes reopen against their original rules. | 86 | [#10](https://github.com/jortega0033/bike-service-parts-configurator/issues/10) |
| 4 | Alternatives by supplier. Fifty small multi-supplier cases match the exact best prices. | 90 | [#11](https://github.com/jortega0033/bike-service-parts-configurator/issues/11) |
| 5 | Stable substitution and locks. Seventy locked cases preserve existing roles and find the exact remaining optimum. | 88 | [#12](https://github.com/jortega0033/bike-service-parts-configurator/issues/12) |
| 6 | Portable quote evidence. Thirty archived bundles reproduce their choices and conflicts. | 92 | [#13](https://github.com/jortega0033/bike-service-parts-configurator/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 525 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/bike-service-parts-configurator/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
