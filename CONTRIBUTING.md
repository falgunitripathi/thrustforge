# Contributing to ThrustForge

Thanks for helping improve ThrustForge! It is a teaching tool for
engineering students, so feedback from students and instructors is just
as valuable as code.

## Report a bug or a physics error

Open an issue at <https://github.com/falgunitripathi/thrustforge/issues>.
To help us fix it quickly, please include:

- **Which engine** (and variant, if any) you were using.
- **A shareable link.** Click "Copy shareable link" on the site and paste
  it in; it records every input you had set.
- **What you expected and what you saw.** For a physics error, say which
  value looks wrong and, if you can, where the expected value comes from
  (a textbook example, a hand calculation, a published engine figure).
- Your browser and device, if the problem is with the layout.

## Ask for help or suggest an idea

Questions about using the site, and ideas for new features or
challenges, are welcome as issues too. Please start the title with
`Question:` or `Idea:` so they are easy to spot.

## Contribute code

The repository has two parts that must stay in step:

- `aeropropsim/` is the Python engineering core, tested with pytest.
- `web/` is the website (Vite + React). Its physics in
  `web/src/physics/` is a direct JavaScript port of the Python core.

### Set up

You need Python 3.9 or newer and Node.js 22 or newer
(the version the deploy workflow uses).

```bash
pip install -e ".[dev]"      # Python core and test tools
cd web
npm install                  # website dependencies
npm run dev                  # start the site locally
```

### Before opening a pull request

1. Run the Python tests from the repository root:

   ```bash
   pytest -q
   ```

2. If you changed any physics (in `aeropropsim/` or
   `web/src/physics/`), make the same change in both places and run the
   parity check from `web/`. It compares every value from the Python and
   JavaScript versions and must pass:

   ```bash
   npm run parity
   ```

3. Run the linter and make sure the site builds:

   ```bash
   npm run lint
   npm run build
   ```

4. Keep the interface simple and student-friendly: plain language, no
   developer notes on screen, and labels that do not overlap. If you fix
   a bug in one engine, check whether the same bug exists in the others.

Open the pull request against `main` with a short description of what
changed and why. For physics changes, name the source of the formula.

## Code of conduct

Be kind and respectful. Everyone here is learning, including the
maintainers.
