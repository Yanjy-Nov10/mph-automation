---
name: mph-automation
description: Use when automating COMSOL Multiphysics models from Python with MPh, including .mph model scripting, parameter sweeps, result extraction, model export, and Java API escape hatches. Trigger when the user mentions MPh, COMSOL, Comsol, Multiphysics, .mph files, mph.start, client.load, model.solve, model.evaluate, model.java, or automating simulations.
---

# MPh Automation

Use this skill for Python automation of COMSOL Multiphysics through the `MPh` package.

MPh is a Pythonic wrapper around COMSOL's Java API through JPype. It is strongest for automating existing `.mph` models: load a model, inspect labels, change parameters, build geometry, mesh, solve studies, evaluate results, run configured exports, and save compacted or derived models. Use `model.java` or `node.java` when MPh's wrapper does not expose a needed COMSOL operation.

## When To Use

Use this skill when the user asks about:

- Python control of COMSOL or MPh.
- `.mph` model automation, solving, exporting, or compacting.
- Parameter sweeps, optimization loops, or batch simulations driven by Python.
- Reading COMSOL results such as fields, capacitance, temperatures, forces, or tables.
- Translating COMSOL Java API snippets into Python/MPh.
- MPh, JPype, COMSOL startup, licensing, dataset, or single-client errors.

Do not use this for unrelated Python, finite-element theory, or numerical analysis unless COMSOL/MPh automation is part of the task.

## Load Only What You Need

Keep this entry point light. Do not read every reference file by default.

- Need exact API capabilities, method names, source-map details, or wrapper caveats: read `references/api-map.md`.
- Need runnable scripts, automation workflows, sweeps, exports, multiprocessing, or Java escape-hatch examples: read `references/patterns.md`.
- Need troubleshooting, limitations, startup diagnosis, evaluation issues, or parallel execution guidance: read `references/debugging-and-limits.md`.

If the task is simple, answer from the core workflow and hard constraints below without loading references.

## Core Workflow

For automation tasks, prefer this sequence:

1. Verify the environment: `import mph`, `mph.__version__`, `client = mph.start(cores=1)`, `client.version`, and `client.modules()`.
2. Load or create the model: `model = client.load('model.mph')` or `client.create('name')`.
3. Inspect labels before guessing: `model.parameters()`, `model.studies()`, `model.datasets()`, `model.exports()`, `model.problems()`, and `mph.tree(model, max_depth=2)`.
4. Modify through MPh first: `model.parameter(...)`, `model.description(...)`, `model.build(...)`, `model.mesh(...)`, `model.solve(...)`
5. Evaluate solution datasets with explicit expressions, units, dataset names, and `inner`/`outer` indices when needed.
6. Export through preconfigured export nodes or save with `model.save(...)`.
7. Use `.java` only when a high-level MPh method cannot express the COMSOL operation.

Minimal pattern:

```python
import mph

client = mph.start(cores=1)
model = client.load('model.mph')

print(client.version)
print(model.parameters())
print(model.studies())
print(model.datasets())

model.parameter('d', '1[mm]')
model.build()
model.mesh()
model.solve()

result = model.evaluate('ec.normE', dataset='solution')
model.export()
model.save('model_solved.mph')
```

## Hard Constraints

- Only one COMSOL client/JVM can run in one Python process.
- `mph.start()` returns the existing client on later calls.
- Use separate Python processes, not threads, for true parallel simulation.
- Call `mph.start()` from the same thread that will use the client.
- COMSOL labels matter. Inspect model labels; do not assume tags or GUI names.
- `model.evaluate()` supports solution datasets, not arbitrary derived datasets.
- Check `client.modules()` and `model.modules()` when licensing or model loading fails.
- Ctrl+C during long COMSOL/JPype operations can crash the Python session.
- `model.save()` with no path overwrites the original model file.

## Environment Verification

Before relying on MPh/COMSOL in a new session, verify your environment:

```python
import mph
print('MPh version:', mph.__version__)
client = mph.start(cores=1)
print('COMSOL version:', client.version)
```

Use `client.version`, not `client.version()`. The client version is a string property, not a callable.

## Preferred Answer Style

- Start from the user's concrete model, path, expression, or error.
- Ask for the `.mph` file path, study/dataset labels, or error text only when needed.
- Prefer small runnable scripts over abstract advice.
- For failures, reproduce the smallest startup/load/solve/evaluate step first, then expand.
- Explain when `.java` is necessary and keep Java API calls isolated and explicit.

---

*This skill is not affiliated with or endorsed by COMSOL AB or the MPh project. COMSOL and COMSOL Multiphysics are trademarks or registered trademarks of COMSOL AB. MPh is an open-source project licensed under the MIT License.*