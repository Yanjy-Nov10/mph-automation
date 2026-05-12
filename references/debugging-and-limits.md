# MPh Debugging And Limits

Read this when troubleshooting MPh/COMSOL startup, model solve failures, evaluation problems, or parallel execution.

## Hard Constraints

- Only one COMSOL client/JVM can run inside one Python process.
- `mph.start()` returns the existing client on later calls.
- `mph.Client()` raises if the JVM is already started.
- For true parallel simulation, use separate Python processes, not threads.
- `mph.start()` must be called from the same thread that will use the client.
- Interrupting long COMSOL/JPype operations with Ctrl+C can crash the Python session.
- MPh defaults to `client-server` session mode.
- Stand-alone mode is faster but only works out of the box on Windows; Linux/macOS usually need COMSOL shared-library paths in `LD_LIBRARY_PATH` or `DYLD_LIBRARY_PATH`.
- `mph.tree()` and repeated `Node.java` traversal can be slow in client-server mode.
- `model.evaluate()` supports solution datasets, not arbitrary derived datasets.
- COMSOL module/license availability matters. Check `client.modules()` and `model.modules()`.

## Startup Troubleshooting

1. Confirm package import:

```powershell
python -c "import mph; print(mph.__version__)"
```

2. Confirm COMSOL discovery and startup:

```powershell
python -c "import mph; c=mph.start(cores=1); print(c.version); print(c.modules())"
```

3. If multiple Python interpreters exist, use the target interpreter explicitly:

```powershell
py -3.11 -m pip show mph
py -3.11 -c "import mph; c=mph.start(cores=1); print(c.version)"
```

4. If multiple COMSOL versions exist, specify one:

```python
client = mph.start(version='6.4', cores=1)
```

5. On Windows, stand-alone can reduce overhead:

```python
import mph
mph.option('session', 'stand-alone')
client = mph.start(cores=1)
```

## Model Troubleshooting Checklist

1. Confirm the same model opens and solves in the COMSOL GUI.
2. Print `model.parameters()`, `model.studies()`, `model.datasets()`, and `model.exports()` to confirm exact labels.
3. Use `mph.tree(model, max_depth=2)` and `mph.tree(model/'target group')` to locate nodes by label.
4. Run `model.problems()` after `build`, `mesh`, and `solve`.
5. Check `client.modules()` and `model.modules()` for licensing mismatch.
6. If `Node.property()` fails, inspect `node.properties()` and `mph.inspect(node.java)`.
7. If a convenience method cannot express an operation, translate the COMSOL Java API through `.java`.
8. If evaluating a result fails, verify the dataset is a solution dataset and the solution has been computed.
9. For time-dependent or parametric results, inspect `model.inner(dataset)` and `model.outer(dataset)`.
10. For long sweeps, checkpoint results to disk; do not rely on catching `KeyboardInterrupt`.

## Common Failure Patterns

### `Only one client can be instantiated per Python session`

Cause: trying to create more than one COMSOL/JVM client in a process.

Fix: reuse `mph.start()` or move parallel jobs into separate processes.

### Model labels not found

Cause: code uses guessed study/dataset/export labels.

Fix: inspect first:

```python
print(model.studies())
print(model.datasets())
print(model.exports())
mph.tree(model, max_depth=2)
```

### Evaluation returns unexpected shape

Cause: `model.evaluate()` always returns NumPy arrays or lists of arrays, and dimensionality depends on global/local/particle/time/parametric data.

Fix: inspect shape before casting:

```python
value = model.evaluate(expr, unit, dataset)
print(type(value), getattr(value, 'shape', None), value)
```

### Derived dataset not supported

Cause: MPh `evaluate()` expects solution datasets.

Fix: use the underlying COMSOL Java API via `model.java` or create/use appropriate evaluation nodes.

## Observed Usage Patterns

- Official MPh docs and demos are the canonical reference.
- Community usage commonly starts with `client = mph.start()`, `model = client.load(...)`, `model.solve(...)`, and `model.evaluate(...)`.
- Advanced COMSOL projects often use `model.java` or `node.java` for operations not covered by MPh's wrapper.
- GitHub searches for `import mph` are noisy because unrelated projects also use an `mph` name. Verify that examples import the PyPI `MPh` package and interact with COMSOL before copying patterns.

## Reference Links

- MPh repository: https://github.com/MPh-py/MPh
- MPh docs: https://mph.readthedocs.io
- Tutorial: https://mph.readthedocs.io/en/stable/tutorial.html
- Demonstrations: https://mph.readthedocs.io/en/stable/demonstrations.html
- API: https://mph.readthedocs.io/en/stable/api.html
- Limitations: https://mph.readthedocs.io/en/stable/limitations.html