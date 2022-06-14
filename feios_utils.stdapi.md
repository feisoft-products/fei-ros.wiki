## STDAPI vs. FUNCS
* `stdapi` is faster,more stable and more modern.
* However,due to some reasons,there is still people using feios before 0.4.0.
* `stdapi` is not compatible to these versions.
* So then you have to use `funcs`.

## Usage
### Console
#### Printing
* `out` prints on the same line:
```python
>>>out("something")
something>>>
```
* `outl` is normal print.

-------------------------------

#### Running
* `run` runs a list of commands.
* `runbatch` runs from file and convert them into commands.
* `load_cmd` loads one command.

#### Miscellaneous
* `run_expr` runs a math expression.
* `clear` cleans the console.

