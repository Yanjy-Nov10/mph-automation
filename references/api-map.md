# MPh API And Source Map

Read this when you need exact API capabilities, repository structure, or implementation-level caveats.

## Public API

- `mph.start(cores=None, version=None, port=0)`: starts a local COMSOL session and returns a `Client`. Later calls return the existing client.
- `mph.option(name, value)` / `mph.config`: runtime and persisted options.
- `mph.Client`: manages COMSOL client sessions and loaded models.
- `mph.Server`: starts/stops external COMSOL server processes.
- `mph.Model`: wraps a COMSOL model returned by `client.load()` or `client.create()`.
- `mph.Node`: wraps model tree nodes; navigate with `/`, e.g. `model/'physics/electric currents'`.
- `mph.tree(node, max_depth=None)`: prints model tree branches.
- `mph.inspect(java_or_node)`: introspects underlying Java objects.

## Source Map

- `mph/__init__.py`: public package surface.
- `mph/config.py`: options. Defaults: `session='client-server'`, `caching=False`, `classkit=False`. Config can load from `MPh.ini` in cwd, user config, or package directory.
- `mph/discovery.py`: COMSOL installation discovery. Windows uses Registry plus `where comsol`; Linux/macOS search default install locations plus `which comsol`.
- `mph/session.py`: implements `mph.start()`, session mode selection, single-thread/single-client behavior, client-server startup, JVM cleanup.
- `mph/server.py`: wraps external COMSOL server process; supports `cores`, `version`, `port`, `multi`, `timeout`, extra args.
- `mph/client.py`: starts JPype/JVM; initializes stand-alone client or connects to server; exposes `models`, `names`, `files`, `modules`, `load`, `caching`, `create`, `remove`, `clear`, `connect`, `disconnect`.
- `mph/model.py`: workflow wrapper: inspection, build/mesh/solve, evaluate/inner/outer, parameter/property/create/remove, import/export/clear/reset/save.
- `mph/node.py`: model-tree wrapper: built-in group mapping, aliases, path escaping via doubled slashes, Python/Java property conversion, selections, toggles, feature creation/removal, `tree`, `inspect`.

## Model Methods

Inspection:

- `name()`, `file()`, `version()`
- `functions()`, `components()`, `geometries()`, `selections()`
- `physics()`, `multiphysics()`, `materials()`, `meshes()`
- `studies()`, `solutions()`, `datasets()`, `plots()`, `exports()`
- `modules()`, `problems()`

Solving:

- `build(geometry=None)`
- `mesh(mesh=None)`
- `solve(study=None)`

Evaluation:

- `inner(dataset=None)` for time-dependent inner solution indices and values.
- `outer(dataset=None)` for parametric sweep outer solution indices and values.
- `evaluate(expression, unit=None, dataset=None, inner=None, outer=None)` returns NumPy arrays or lists of arrays.

Interaction:

- `parameter(name, value=None, evaluate=False)`
- `parameters(evaluate=False)`
- `description(name, text=None)`, `descriptions()`
- `property(node, name, value=None)`, `properties(node)`
- `create(node, *arguments)`, `remove(node)`

Files:

- `import_(node, file)`
- `export(node=None, file=None)`
- `clear()`, `reset()`, `save(path=None, format=None)`

## Node Notes

- Built-in groups include `parameters`, `functions`, `components`, `geometries`, `views`, `selections`, `coordinates`, `variables`, `couplings`, `physics`, `multiphysics`, `materials`, `meshes`, `studies`, `solutions`, `batches`, `datasets`, `evaluations`, `tables`, `plots`, `exports`.
- Common singular aliases are accepted, e.g. `geometry` -> `geometries`, `study` -> `studies`, `dataset` -> `datasets`.
- If a node label contains `/`, escape it as `//` in MPh paths.
- `Node.java` resolves by traversing the model tree, so repeated access can be expensive in client-server mode.
- Use `node.properties()` and `mph.inspect(node.java)` to discover valid property names.

## Canonical Demos

- `demos/create_capacitor.py`: full model creation and `.java` escape hatches.
- `demos/compact_models.py`: batch loading, clearing solutions/mesh/plots, reset history, save.
- `demos/worker_pool.py`: multiprocessing pattern for parallel sweeps.