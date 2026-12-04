# Bike Service Parts Configurator

Phase 1 of [the program](https://github.com/jortega0033/bike-service-parts-configurator/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Quote a whole kit with compatible options | Find the cheapest configuration under the entered rules | The example gives F1 with W1 for 290 cents |
| See which shop rules conflict | Provide a deletion-minimal set and witnesses | Pinning F2 with W1 gives a three-rule conflict |
| Share the decision offline | Save inputs and the checked explanation | The saved case and export reproduce it |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable inputs and exact results. Exports retain the source revision.

Phase 1 uses a fictional catalog, up to 12 roles and eight parts per role. The shop supplies pair compatibility and price data. Results depend on those entered rules.

### Core method

1. Each named role has a finite option domain with exact integer cents. Tables declare allowed pairs on adjacent roles, and pinned options restrict domains. Represent retained domains as bitsets and keep stable part IDs.
2. Propagate arc consistency by deleting an option when there is no compatible option in the neighboring domain. Choose the smallest remaining domain and branch in stable price and ID order. Bound total price with the sum of remaining role minima, keeping possible ties. Verify each found kit against all input rules.
3. For an infeasible complete search, shrink the enabled rule set by trying one deletion at a time. Return a deletion-minimal inconsistent core. Check that the retained rules have no full assignment and that removing any one yields a valid witness. Report unfinished if a search or core check is capped.
4. Compare exact results against a separate Cartesian reference on 280 small cases. Use a pinned 12-role chain whose adjacent variant indices must agree for a larger checked run.

### Data contracts

- Catalog holds role keys, option keys and costs, allowed pair tables and optional pins. Result holds exact cost and selection or a checked conflict with its witnesses.
- Proof status distinguishes complete optimum, complete conflict and unfinished run.

### Local workflow and failure boundaries

Open the four-part catalog, run the exact kit search, then pin F2 and W1 and export the checked conflict. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Front parts F1 and F2 cost 200 and 170. Wheel parts W1 and W2 cost 90 and 150. Legal pairs are F1/W1 and F2/W2. The exact best kit costs 290.
2. Pin F2 and W1 together. Those two pins and the allowed-pair table form a minimal conflict. Removing each one permits a valid kit.
3. Tied kit costs preserve the lexicographically first role and part keys.
4. BC-Large has roles numbered 0 through 11 and options numbered 0 through 7 in every role. Each option costs its number plus one. Adjacent roles permit equal option numbers. The checked optimum uses option zero throughout and costs 12 cents.

Match cost and feasibility on 280 exhaustive small catalogs. The worked kit chooses F1 and W1 for 290 cents.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/bike-service-parts-configurator/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match cost and feasibility on 280 exhaustive small catalogs. The worked kit chooses F1 and W1 for 290 cents.
2. Verify every incompatible core and a witness after removing each rule. A capped search cannot claim a complete core.
3. Complete a 12-role eight-option chain within 60 seconds on the recorded CPU. In offline Chrome, save, reopen and export a kit or its checked conflict.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 BC-01 Define catalog roles, options and pair rules | The current scaffold | 13 |
| 2 | #3 BC-02 Propagate role compatibility | #2 BC-01 | 13 |
| 3 | #4 BC-03 Solve exact kits and prove conflicts | #3 BC-02 | 16 |
| 4 | #5 BC-04 Compare an exhaustive catalog reference | #2 BC-01 | 13 |
| 5 | #6 BC-05 Build kit and conflict review screens | #4 BC-03 | 13 |
| 6 | #7 BC-06 Connect offline replay and quote export | #5 BC-04, #6 BC-05 | 13 |

Freeze inputs in BC-01. The engine follows BC-02 and BC-03. Reference work in BC-04 can start after input format is fixed. The browser and verification tickets bring the results together.
