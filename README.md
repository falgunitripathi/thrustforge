# ThrustForge

**An interactive, browser-based jet-engine cycle solver for learning
gas-turbine propulsion.**

👉 **Try it:** <https://falgunitripathi.github.io/thrustforge/>

Pick an engine, a flight condition and component parameters, and the
whole thermodynamic cycle re-solves instantly: temperature and pressure
at every station, fuel-air ratio, thrust, fuel consumption (TSFC) and
thermal, propulsive and overall efficiency. Click any number to see the
formula behind it, with the values substituted, like a textbook worked
solution.

ThrustForge is made for undergraduate (B.Tech) mechanical and aerospace
engineering students and their instructors. It runs entirely in the
browser, with no server, sign-up or installation.

**License:** MIT (see [LICENSE](LICENSE)). **Found a bug or a physics
error?** See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report it,
ask for help, or contribute code.

## What you can do

**Engines:** turbojet, turboprop, turboshaft, turbofan, propfan
(open rotor), turboramjet, ramjet and scramjet.

**Variants:** afterburner (turbojet and turbofan), two-spool turbojet,
and mixed-flow, geared and three-spool turbofans.

**Tools:**

- Clickable formulas for every result, in a textbook-style side panel
- An expandable engine diagram with numbered station labels
- Engine-vs-engine comparison at the same flight condition
- A "Which engine wins?" chart of TSFC against flight Mach number
- Fuel selector and fuel comparison
- Parameter sweeps and saved configurations for every engine
- Optional real-engine presets (for example CFM56, T56, J79, J58,
  Olympus 593) to compare the simple model with published figures
- A guided tour for newcomers and seven "try this" challenges
- Shareable links: every input is stored in the URL

## Using it in teaching

- **In class:** change one parameter live (bypass ratio, pressure ratio,
  turbine inlet temperature) and let students predict the effect first.
- **For homework:** students solve a design point by hand, then check
  every intermediate station value against the site.
- **For exploration:** the challenges and the "Which engine wins?" chart
  give open-ended tasks, such as finding the flight Mach number where a
  ramjet overtakes a turbojet.
- **Sharing a starting point:** set up a case, click "Copy shareable
  link" and send it to the class.

## Repository layout

```
web/              The website (Vite + React)
  src/physics/    The cycle solver in JavaScript, one file per engine/component
  src/components/ The interface
  scripts/        Python↔JavaScript parity check
aeropropsim/      The same solver in Python (the original, tested core)
tests/            pytest suite for the Python core (125 tests)
examples/         A runnable Python worked example
scripts/          Helpers that dump Python results for the parity check
reference/        Notes on the formulas used for each engine
paper/            Draft paper for the Journal of Open Source Education
```

## Run the website locally

Requires Node.js 22 or newer.

```bash
cd web
npm install
npm run dev       # start a local development server
npm run build     # build the static site into web/dist/
```

The live site is deployed to GitHub Pages by GitHub Actions
(`.github/workflows/deploy-web.yml`) on every push to `main` that
changes `web/`.

## Use the Python core

Requires Python 3.9 or newer.

```bash
pip install -e ".[dev]"
pytest -q                                  # run the 125 tests
python examples/design_point_example.py    # solve and print one turbojet design point
```

A minimal design-point solve:

```python
from aeropropsim.engine import EngineConfig, solve_engine

result = solve_engine(EngineConfig(altitude_m=9000.0, mach_flight=0.8,
                                   pi_c=15.0, T04=1450.0))
print(result.performance)   # thrust, TSFC, efficiencies
print(result.stations)      # stagnation state at each engine station
```

Each engine has its own module (`turbofan.py`, `ramjet.py`,
`scramjet.py` and so on) following the same pattern.

## How the physics is checked

ThrustForge has two copies of the solver: Python (`aeropropsim/`) and
JavaScript (`web/src/physics/`). Three kinds of check keep them correct:

1. **Against a published textbook example.**
   `tests/test_validation_ganesan_example_7_5.py` reproduces Worked
   Example 7.5 of V. Ganesan, *Gas Turbines*, 3rd ed. (Tata McGraw Hill):
   a complete single-spool turbojet design point. Every station value and
   the final thrust (6745 N) and specific fuel consumption
   (0.140 kg/(N·h)) match the book to within rounding.
2. **Physical consistency.** Tests confirm that energy balances close,
   that stage-by-stage pressure ratios multiply back to the overall
   value, that station states round-trip, and that choked nozzles are
   exactly sonic.
3. **Python and JavaScript agree.** From `web/`, `npm run parity` runs a
   set of engine configurations through both versions and compares every
   intermediate and final value to a relative tolerance of 1e-9. Run it
   after changing any physics.

Formulas follow standard undergraduate references, chiefly Ganesan's
*Gas Turbines* and the NPTEL course *Introduction to Airbreathing
Propulsion* (Prof. Ashoke De, IIT Kanpur).

## Model assumptions and limits

ThrustForge is a teaching model. It deliberately covers what an
undergraduate propulsion course covers:

- **Single design point.** Each solve sizes the cycle for the inputs
  given. Mission analysis uses a generic, textbook-shaped compressor map
  for off-design behaviour, so its trends are meaningful but its exact
  numbers are illustrative.
- **Constant gas properties** (separate values for the cold and hot
  sections).
- **ISA troposphere only (0 to 11 km)** for every engine, including the
  ramjet and scramjet.
- **Not modelled:** reheat (a second combustor between turbines),
  regenerative and intercooled cycles, turbine blade cooling, blade-level
  velocity-triangle design, and bell-shaped nozzle contours.

### Where textbooks differ

Checking against two sources exposed places where textbooks use
different, legitimate conventions. ThrustForge implements both and
documents which is the default and why:

- **Intake efficiency:** Ganesan interpolates actual against ideal
  pressure rise; the NPTEL notes scale the Mach-number term. The default
  is the NPTEL form (`intake.py`).
- **Choked-nozzle exit temperature:** the default is independent of
  nozzle efficiency, as an adiabatic nozzle conserves stagnation
  enthalpy; Ganesan's form, used only to reproduce his example, folds the
  efficiency in (`nozzle.py`).
- **Fuel-air ratio:** the solver uses the full energy balance; the
  common simplified estimate differs by about 11% at the Ganesan test
  point (`combustor.py`).
- **Overall efficiency:** η₀ = η_th·η_p and η₀ = T·V/(ṁ_f·Q_R) agree
  only as the fuel-air ratio tends to zero; a test documents the gap.

Other judgement calls are flagged with a comment where they occur in the
code. A few default values with no number in the sources (combustor
pressure loss 5%, kerosene heating value 43 MJ/kg, axial turbine stage
efficiency 0.90) are standard literature values and can be changed in
the interface.

## Paper

A short paper describing ThrustForge is being prepared for the
[Journal of Open Source Education](https://jose.theoj.org/). The draft
is in [paper/](paper/).

## Contributing

Bug reports, physics corrections and ideas are very welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md).

*(Naming note: the Python package is called `aeropropsim`, the project's
original working name.)*
