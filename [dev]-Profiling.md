Profiler calls for Python, copy-paste ready (because I keep forgetting the syntax and trudging through `git reflog` is no fun).
You can set these up with PyCharm as [live templates](https://www.jetbrains.com/help/pycharm/tutorial-creating-and-applying-live-templates-code-snippets.html#creating-live-template) too.

See also [[dev] Parent call tracing](/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Parent-call-tracing) for a useful recipe for figuring out where those calls are coming from.

#### Enable (put before code you want to profile)

```python
import cProfile, pstats, io
pr = cProfile.Profile()
pr.enable()
```

#### Disable (put after code you want to profile)

```python
pr.disable()
s = io.StringIO()
ps = pstats.Stats(pr, stream=s).sort_stats('cumtime')
ps.print_stats()
bolt.deprint(s.getvalue())
```