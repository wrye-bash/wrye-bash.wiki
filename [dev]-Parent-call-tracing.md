It can be really annoying to figure out where some mysterious calls found via [profiling](/wrye-bash/wrye-bash/wiki/%5Bdev%5D-Profiling) come from.
Something like this helps:
```diff
+    _parent_cache = set()
+    _is_on = False
     def isfile(self):
+        if self._is_on:
+            parent_frame = sys._getframe(1)
+            code_obj = parent_frame.f_code
+            calling_loc = f'{code_obj.co_filename}:{parent_frame.f_lineno}' \
+                          f'({code_obj.co_name})'
+            if calling_loc not in self._parent_cache:
+                self._parent_cache.add(calling_loc)
+                deprint(f'Called from {calling_loc}')
         return os.path.isfile(self._s)
```

Change `_is_on` to True once you want to start monitoring, change it to False once you're done.

Output looks like this:
```
bolt.py  814 isfile: Called from E:\Infernio\Desktop\Programming\wrye-bash\Mopy\bash\bosh\__init__.py:476(__init__)
bolt.py  814 isfile: Called from E:\Infernio\Desktop\Programming\wrye-bash\Mopy\bash\bosh\__init__.py:640(setGhost)
```

Copy-pastable version:

```python
_parent_cache = set()
_is_on = False

if self._is_on:
    parent_frame = sys._getframe(1)
    code_obj = parent_frame.f_code
    calling_loc = f'{code_obj.co_filename}:{parent_frame.f_lineno}' \
                  f'({code_obj.co_name})'
    if calling_loc not in self._parent_cache:
        self._parent_cache.add(calling_loc)
        deprint(f'Called from {calling_loc}')
```