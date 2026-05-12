# MPh Automation Patterns

Read this when the user asks for runnable scripts or workflow templates.

## Environment Verification

```python
import mph

print('MPh:', mph.__version__)
client = mph.start(cores=1)
print('COMSOL:', client.version)
print('Cores:', client.cores)
print('Licensed modules:', client.modules())
```

For a specific Windows Python launcher version:

```powershell
py -3.11 -m pip install mph
py -3.11 -c "import mph; print(mph.__version__); c=mph.start(cores=1); print(c.version)"
```

## Load And Inspect

```python
import mph

client = mph.start(cores=1)
model = client.load('model.mph')

print('Model:', model.name())
print('File:', model.file())
print('Saved with COMSOL:', model.version())
print('Parameters:', model.parameters())
print('Descriptions:', model.descriptions())
print('Geometry:', model.geometries())
print('Meshes:', model.meshes())
print('Physics:', model.physics())
print('Studies:', model.studies())
print('Datasets:', model.datasets())
print('Exports:', model.exports())
print('Required modules:', model.modules())

if model.problems():
    for problem in model.problems():
        print(problem['category'], problem['node'], problem['message'])
```

Interactive exploration:

```python
mph.tree(model, max_depth=2)
mph.tree(model/'physics')
mph.inspect((model/'studies').java)
```

## Modify, Build, Mesh, Solve

```python
model.parameter('d', '1[mm]')
model.description('d', 'electrode spacing')
print(model.parameter('d', evaluate=True))

model.build('geometry')
model.mesh('mesh')
model.solve('static')
```

If no node name is supplied, MPh runs all applicable sequences:

```python
model.build()
model.mesh()
model.solve()
```

## Evaluate Results

Global expression:

```python
C = model.evaluate('2*es.intWe/U^2', 'pF')
print(float(C))
```

Field/local values:

```python
x, y, E = model.evaluate(['x', 'y', 'es.normE'])
imax = E.argmax()
print(E.max(), x[imax], y[imax])
```

Time-dependent dataset:

```python
expr = '2*ec.intWe/U^2'
first = model.evaluate(expr, 'pF', dataset='time-dependent', inner='first')
last = model.evaluate(expr, 'pF', dataset='time-dependent', inner='last')
indices, times = model.inner('time-dependent')
```

Parametric sweep dataset:

```python
indices, values = model.outer('parametric sweep')
for outer_index in indices:
    result = model.evaluate(expr, 'pF', dataset='parametric sweep', inner='first', outer=int(outer_index))
```

## Export, Save, Compact

```python
model.export()
model.export('image', 'field.png')
model.export('data', 'field.txt')

model.save('model_solved.mph')
model.save('model_java.java', format='Java')

model.clear()
model.reset()
model.save('model_compacted.mph')
```

Warn before `model.save()` with no path because it overwrites the original file.

## Sequential Parameter Sweep

```python
from pathlib import Path
import csv
import mph

client = mph.start(cores=1)
model = client.load('model.mph')

rows = []
for d in [0.5, 1.0, 1.5, 2.0, 2.5]:
    model.parameter('d', f'{d}[mm]')
    model.solve('static')
    C = model.evaluate('2*es.intWe/U^2', 'pF')
    rows.append({'d_mm': d, 'C_pF': float(C)})

with Path('sweep.csv').open('w', newline='') as stream:
    writer = csv.DictWriter(stream, fieldnames=['d_mm', 'C_pF'])
    writer.writeheader()
    writer.writerows(rows)
```

## Multiprocessing Parameter Sweep

Use separate processes because one Python process can host only one COMSOL client:

```python
from multiprocessing import Process, Queue, cpu_count
from queue import Empty
import mph


def worker(jobs, results):
    client = mph.start(cores=1)
    model = client.load('model.mph')
    while True:
        try:
            d = jobs.get(block=False)
        except Empty:
            break
        model.parameter('d', f'{d}[mm]')
        model.solve('static')
        C = model.evaluate('2*es.intWe/U^2', 'pF')
        results.put((d, float(C)))


def main():
    values = [0.5, 1.0, 1.5, 2.0]
    jobs = Queue()
    for value in values:
        jobs.put(value)

    results = Queue()
    processes = []
    workers = min(cpu_count(), len(values))
    for _ in range(workers):
        process = Process(target=worker, args=(jobs, results))
        processes.append(process)
        process.start()

    rows = [results.get() for _ in values]
    for process in processes:
        process.join()

    print(sorted(rows))


if __name__ == '__main__':
    main()
```

## Batch Process Models

```python
from pathlib import Path
import mph

client = mph.start(cores=1)
for file in Path.cwd().glob('*.mph'):
    model = client.load(file)
    model.solve()
    model.export()
    model.save(file.with_stem(file.stem + '_solved'))
    client.remove(model)
```

## Create Or Modify Model Tree

```python
import mph

client = mph.start()
model = client.create('block of ice')

geometries = model/'geometries'
geometry = geometries.create(3, name='geometry')
block = geometry.create('Block', name='ice block')
block.property('size', ['0.1', '0.2', '0.5'])
model.build(geometry)
model.save('block_of_ice.mph')
```

When MPh cannot express an operation, use Java API directly:

```python
pymodel = client.create('Model')
model = pymodel.java
model.modelNode().create('comp1')
model.geom().create('geom1', 3)
model.geom('geom1').feature().create('blk1', 'Block')
model.geom('geom1').feature('blk1').set('size', ['0.1', '0.2', '0.5'])
model.geom('geom1').run('fin')
pymodel.save('model.mph')
```

When translating Java examples, remove Java boilerplate and replace `new String[]{...}` with Python lists.