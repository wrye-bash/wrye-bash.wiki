Profiler calls for Python, copy-paste ready (because I keep forgetting the syntax and trudging through `git reflog` is no fun).
You can set these up with PyCharm as [live templates](https://www.jetbrains.com/help/pycharm/tutorial-creating-and-applying-live-templates-code-snippets.html#creating-live-template) too.

#### Enable (put before code you want to profile)

```python
import cProfile, pstats, StringIO
pr = cProfile.Profile()
pr.enable()
```

#### Disable (put after code you want to profile)

```python
pr.disable()
s = StringIO.StringIO()
ps = pstats.Stats(pr, stream=s).sort_stats('cumulative')
ps.print_stats()
bolt.deprint(s.getvalue())
```

TODO: On py3, change `StringIO` import to `io` (can't do that
on py2 because print_stats writes `str`s, grr)