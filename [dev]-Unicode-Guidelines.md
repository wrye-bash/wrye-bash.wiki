These are general best practices when dealing with Unicode and strings in general in Wrye Bash.
This page was once very important (you can browse its history if you want), but since py3 is basically obsolete.

Still, here's some tips:

* Reading/writing files under strict control of Wrye Bash:  
  This means `.csv` files used for Bashed Patches and Import/Export, readme files in wtxt format for generating html readmes, etc.
  Right now, we use `utf-8-sig` for these:
    ```py
    with file.open('w',encoding='utf-8-sig') as out:
    ```
  But we really shouldn't. UTF-8 with BOM makes little sense and the standard recommends against it.
  In the future, we'll want to refactor them to use make the BOM optional and stop writing it out.

* Reading/writing files under control of other programs:  
  * BOSS: specified to use UTF-8 with BOM, so always use that.
  * OBMM: 'config' file in omod conversion data.  No specification for how it outputs, so use the `bolt.decoder` function.
    OBMM will read the 'config' file fine if you encode (just the strings) in UTF-8, so use that.
  * plugins.txt: doesn't appear to accept any filenames not in cp1252 in Skyrim.
    Apparently Oblivion can take unicode, but we just use cp1252 here too and it seems to work.
  
  Where we have a required encoding for files, catch any `UnicodeDecodeError`s, as that
  means the file isn't saved in the correct encoding.  Then inform the user of the
  discrepancy.

  Others:  A good example of this is the 'author' field in a mod. 
  * Use `bolt.decoder` for input. This will utilize `chardet` to attempt to pick the best encoding.
    Failing that, it will use an encoding that does not throw a `UnicodeDecodeError`.
  * Use `bolt.encode` for output. This will try various codecs that don't throw a `UnicodeEncodeError`, then, using `chardet`, see if that encoded string gets detected as the same encoding used to encode it.
  If not, it will continue to try encodings. If no encoding meets this criteria, it will use the first successful one.
