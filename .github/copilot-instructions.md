# Copilot Instructions for OpenStudio-HPXML

OpenStudio-HPXML models residential buildings described by [HPXML](https://hpxml.nrel.gov/) files and simulates them with EnergyPlus via OpenStudio. It is written in Ruby and run with the OpenStudio CLI (`openstudio`), not system Ruby.

## Repository layout

- `HPXMLtoOpenStudio/` — core measure translating HPXML into an OpenStudio model.
  - `measure.rb` — orchestration (geometry → HVAC → loads → airflow → outputs).
  - `resources/` — one module per domain: `geometry.rb`, `hvac.rb`, `hvac_sizing.rb` (ACCA Manual J/S), `airflow.rb` (infiltration, ducts, ventilation), `waterheater.rb`, `hotwater_appliances.rb`, `internal_gains.rb`, `defaults.rb` (HPXML default values), `hpxml.rb` (HPXML object model), `model.rb` (OpenStudio object helpers, e.g. `Model.add_ems_sensor`), `output.rb`, etc.
  - `resources/hpxml_schematron/EPvalidator.sch` — input validation rules.
- `BuildResidentialHPXML/` — measure that builds HPXML files from simple arguments.
- `BuildResidentialScheduleFile/` — stochastic occupant schedules.
- `ReportSimulationOutput/`, `ReportUtilityBills/` — reporting measures.
- `workflow/run_simulation.rb` — main CLI entry point; `workflow/sample_files/*.xml` are generated sample HPXMLs; `workflow/tests/` holds simulation/regression tests.
- `tasks.rb` — developer tasks (regenerate samples, update measures, run tests).
- `docs/source/*.rst` — Sphinx docs (`workflow_inputs.rst` documents every HPXML input and default).

## Key model conventions

- `spaces` is a Hash mapping HPXML location strings (`HPXML::LocationXXX`) to OpenStudio `Space` objects; each location gets exactly one Space and one ThermalZone (`Geometry.create_or_get_space`). The conditioned space is a single zone (`spaces[HPXML::LocationConditionedSpace]`) that also serves as the HVAC control zone.
- Zone multipliers (`number_of_units`) represent identical dwelling units; account for them in EMS programs and outputs.
- Prefer existing `Model.add_*` helpers over constructing OpenStudio objects directly. Reporting measures share one model across `modelOutputRequests` calls, so helpers must dedupe.
- HPXML defaults belong in `defaults.rb`; validation belongs in `EPvalidator.sch`; never hardcode defaults deep in translation code.
- EnergyPlus EMS Erl allows at most 5 nested `If` levels.

## Coding style

- Ruby, linted by RuboCop (`.rubocop.yml`). Every method needs a YARD doc block with `@param` (with type) and `@return` tags, matching existing files.
- Use `UnitConversions.convert` for unit changes; HPXML values are IP units, OpenStudio/EnergyPlus are SI.
- Comment only non-obvious logic.

## Build, lint, and test

All commands run from the repo root with the OpenStudio CLI:

- Single test file / test: `openstudio HPXMLtoOpenStudio/tests/test_hvac.rb --name=test_name`
- All unit tests: `openstudio tasks.rb unit_tests`
- Simulation tests: `openstudio tasks.rb workflow_tests1` / `workflow_tests2` (slow)
- Run a simulation: `openstudio workflow/run_simulation.rb -x workflow/sample_files/base.xml`
  - `--add-stochastic-schedules` overwrites the input HPXML; run it on a copy, never on tracked sample files.
- After changing measure code, run `openstudio tasks.rb update_measures` (runs RuboCop and updates `measure.xml`). CI fails if this produces diffs.
- After changing sample-file generation (`tasks.rb` / `workflow/hpxml_inputs.json`), run `openstudio tasks.rb update_hpxmls`.

## Pull requests

Follow `.github/pull_request_template.md`. Typical changes need: Schematron updates, sample files, tests (`*/tests/test*.rb`), docs (`docs/source/workflow_inputs.rst`), and a `Changelog.md` entry. Call out any intended changes to sample-file simulation results.
