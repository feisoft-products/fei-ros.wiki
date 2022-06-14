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
* `run` runs a list of commands. (run(l :list[str])
* `runbatch` runs from file and convert them into commands. (runbatch(pof {note :path-to-file}))
* `load_cmd` loads one command. (load_cmd(cmd :str))

#### Miscellaneous
* `run_expr` runs a math expression.  (run_expr(expr :str))
* `clear` cleans the console. (no args)

