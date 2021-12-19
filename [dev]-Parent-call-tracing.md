It can be really annoying to figure out where some mysterious calls found via [profiling](/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Profiling) come from.
Something like this helps:
```diff
+    _parent_cache = set()
     def isfile(self):
+        parent_name = sys._getframe(1).f_code.co_name
+        if parent_name not in self._parent_cache:
+            self._parent_cache.add(parent_name)
+            deprint(f'Called from {parent_name}')
        return os.path.isfile(self._s)
```

Output looks like this:
```
bolt.py  811 isfile: Called from isMissingStrings
bolt.py  811 isfile: Called from setGhost
bolt.py  811 isfile: Called from _fn_version
```