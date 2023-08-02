**Outdated, this entire page needs rewriting for Python 3!**

These are general best practices when dealing with Unicode and strings in general in Wrye Bash.  There are a lot of hidden pitfalls that come up, most of them due to Python 2's implicit conversion between byte strings and Unicode strings.

* Never, **ever** include a `\n` in a translatable string!
  This can brick the generated translation files. You end up with something like this:

```
#: bash\bash.py:452
msgid ""
msgstr "Project-Id-Version: PACKAGE VERSION
POT-Creation-Date: 2011-12-18 18:26+Alaskan Standard Time
PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE
Last-Translator: FULL NAME <EMAIL@ADDRESS>
Language-Team: LANGUAGE <LL@li.org>
MIME-Version: 1.0
Content-Type: text/plain; charset=cp1252
Content-Transfer-Encoding: utf8
Generated-By: pygettext.py 1.5
"
"Wrye Bash could not find a game to manage. Please use\n" # <--- offending \n is right here
"the -o command line argument to specify the game path."
```

When you actually wanted this:

```
#: bash\bash.py:452
msgid "Wrye Bash could not find a game to manage. Please use the -o command line argument to specify the game path."
msgstr ""
```

* When using string literals always make them Unicode:  
    **Good:** `u'Wrye Bash'`, `_(u'Translate me!')`  
    **Bad:** `'Wrye Bash'`, `_('Translate me!')`  
    This is especially important when concatenating strings or using the formatting operator `%`, as mixing Unicode and non-Unicode strings cause implicit conversion to non-Unicode (ASCII), eg. `'Could not open %s, aborting!' % fileName.s` would cause `fileName.s` to be converted to the same encoding as the first string (ASCII), but this is impossible if it contains non-ASCII characters, and a `UnicodeEncodeError` would be thrown.

* Avoid using the `str()` function and the stringizing operator `` ` ``.  They create string objects (duh).  Use `unicode()` or `u'%s'` instead.  
    **Good:** `u'%i' % value`  
    **Bad:** `str(value)`  
    **Bad:** `` `value` ``

* Be careful using the `print` statement (all cases of this have yet to be checked).  When wxPython has control of stdout, this will work fine, as it's redirected to a Unicode compliant output.  However, when going to the console, this will be implicitly encoded to ASCII, or sometimes the user's locale specified encoding.  This will most likely result in a `UnicodeEncodeError`.  `deprint` will safely encode the string to 'mbcs' instead.

* `subprocess.*` calls (`Popen`, `call`, etc)  
    All of these internally use `subprocess.Popen`.  Unfortunately, `subprocess.Popen` implicitly tries to encode the command into ASCII.  In the case where you need to pass a Unicode file name to another program via the `subprocess` module (for example, extracting an archive, where the name is in Unicode), temporarily rename the offending files to a non-Unicode file name, perform the operation, then rename the file back.  `Path.tempMoveTo` is implemented for this purpose, and will ensure the file gets restored properly when used as a contect manager (`with` statement).  `Path.temp` by default produces temporary names that are Unicode safe, that is can be encoded in ASCII.  So for example, extracting "れどめ.7z", would be done like so:
    ```Python
    safePath = file.temp
    with file.tempMoveTo(safePath):
        # Call 7z via subprocess, using safePath instead
    # file is automatically renamed back when using the 'with' statement and 'tempMoveTo'
    ```
  
* Along the lines of the above, trying to call `attrib` to clear the read-only flag will fail for Unicode file names.  Instead, most operation have an alternate method built in, via `os.chmod`.  If you need to explicitly clear the read-only flag (should never be the case), use `Path.clearRO` instead.  It will use `os.chmod` recursively to clear the flag.

* `csvreader`:  
  This module doesn't support Unicode.  Use `bolt.CsvReader` instead, which will automatically encode the lines in UTF-8 first, which `csvreader` can handle.

* urllib.quote:  
  This also won't work with Unicode.  URIs arguably don't have a specification for their encoding, so the best way to handle this is to encode the string in UTF-8, then pass it to `urllib.quote`.  Since `urllib` will use % notation for any characters > 128, in addition to the other stuff (spaces, etc), if you need the string back in unicode, use cp1252.  Example:
    ```Python
    text = text.encode('utf8')
    text = urllib.quote(text)
    text = unicode(text,'cp1252')
    ```

* wx.TextCtrl.LoadFile:  
  Oddly, this one isn't Unicode capable, even in Unicode wxPython.  Instead, open the file via the filesystem, read in the data and decode it appropriately, then pass it to the text control.  Example:
    ```Python
    with open('utf8_file.txt', 'rb') as ins:
        data = ins.read()
    data = unicode(data, 'utf8')
    textCtrl.SetValue(data)
    ```

* Reading/writing files under strict control of Wrye Bash:  
  This means `.csv` files used for Bashed Patches and Import/Export, readme files in wtxt format for generating html readmes, etc.  Always open these using `utf-8-sig`, which will allow UTF-8 with BOM or without. In general, save in `utf-8-sig`, so other programs can read it easier.  Most programs are fine without the BOM, but some need it to read it properly.  The best way to do this is via the `bolt.Path` class, passing the `encoding` keyword-only argument:
    ```Python
    with file.open('w',encoding='utf-8-sig') as out:
    ```
  The encoding must be passed in as a keyword for it to work, that's the way it's been implemented, so allow the usual file.open() arguments to still work.

* Reading/writing files under control of other programs:  
  * BOSS: specified to use UTF-8 with BOM, so always use that.
  * OBMM: 'config' file in omod conversion data.  No specification for how it outputs, so use the `_unicode` function.  OBMM will read the 'config' file fine if you encode (just the strings) in UTF-8, so use that.
  * Oblivion's plugins.txt: appears to accept unicode filenames.  Use `_encode`.
  * Skyrim's plugins.txt: doesn't appear to accept any filenames not in cp1252.
  
  Where we have a required encoding for files, catch any `UnicodeDecodeError`s, as that
  means the file isn't saved in the correct encoding.  Then inform the user of the
  discrepancy.

  Others:  A good example of this is the 'author' field in a mod. 
  * Use `_unicode` for input.  This will utilize Mozilla's encoding detection library to attempt to pick the best encoding.  Failing that, it will use an encoding that does not throw a `UnicodeDecodeError`.
  * Use _encode for output.  This will try various codecs that don't throw a `UnicodeEncodeError`, then using Mozilla's encoding detection library, see if that encoded string gets detected as the same encoding used to encode it.  If not, it will continue to try encodings.  If no encoding meets this criteria, it will use the first successful one.

* Translatable strings:  
  Try to keep newline characters out of the string.  This makes it easier to write the translation files.
  This:
    ```Python
    _(u'Please choose one:\n\n1. A banana.\n2. An apple.')
    ```
  Would be better as:
    ```Python
    _(u'Please choose one:')+u'\n\n'+_(u'1. A banana')+u'\n'+_(u'2. An apple.')
    ```

  Also, keep any wtxt formatting out of the string, so a translator doesn't accidentally change it or remove it, or simply be confused by it.
  This:
    ```Python
    _(u'=== %s results') % fileName.s
    ```
  Would be better as:
    ```Python
    u'=== '+_(u'%s results') % fileName.s
    ```

* String formatting:  
  Use named format characters (still needs to be done for most strings in Wrye Bash).  This is because
  depending on the language, the grammar may need these bits rearranged.
  Example:
    ```Python
    _(u'Apply %s to %s?') % (tweakFile.s, targetFile.s)
    ```

  In a made up pirate language, say this translates to:
    ```Python
    'Should ye be going to change %s by applying the %s?' % (targetFile.s, tweakFile.s)
    ```
  Notice the order of `targetFile` and `tweakFile` are different, but the translator has no way of changing the order in the translation file.  It can only be changed in the code.  So instead, you should use:
    ```Python
    _(u'Apply %(tweakFile)s to %(targetFile)s?') % {'tweakFile':tweakFile.s, 'targetFile':targetFile.s}
    ```
  This way, the translator can specify the string as:
    ```Python
    'Should ye be going to change %(targetFile)s by applying the %(tweakFile)s?'
    ```

* Loading DLLs with `ctypes`:  
  Specifically, loading a DLL that has a full path name that cannot be encoded in ASCII - basically every DLL, because you have no idea where the user will install Bash. Internally, `ctypes` uses `LoadLibraryA` to load DLLs on windows, meaning it tries to encode to ASCII before passing the file name. Silly Python.

  The fix is to manually load the library via `LoadLibraryW`, then pass the handle to `ctypes` to
  gain control. Like this usually:
    ```Python
    try:
        handle = None
        if isinstance(path,unicode) and os.name in ('nt','ce'):
            LoadLibrary = ctypes.windll.kernel32.LoadLibraryW
            handle = LoadLibrary(path)
        dll = ctypes.CDLL(path,handle=handle)
    ```

* The Python interpreter falls flat on its face when you tell it to import a module that happens
  to reside in a directory that contains Unicode.  Specifically, the interpreter tries to encode
  that path in the OS's default encoding (MBCS on Windows), rather than the filesystem's encoding
  (UTF-16 for NTFS/FAT).  So you end up with a "module not found" type of error, since the path
  encodes to something that doesn't exist.

  Solution: Use Import Hooks to fix this.  It doesn't solve the problem for py2exe, and it
  doesn't solve the problem of Windows file associations not working, but at least Bash
  can run in Debug mode just fine.

* Related to the above, Windows file associations don't work properly on Python files located in a path that cannot be encoded using MBCS.  The reason being is Windows correctly tries to pass the path to the Python interpreter, but the Python interpreter then tries to encode that path in MBCS, and can't find the file anymore, and nothing happens.  There's nothing we can really do about this one.

NB: of interest on the C++ side of things - use boost as described in [this post by Wrinklyninja](http://forums.bethsoft.com/topic/1459682-relz-wrye-bash-thread-97/page-5#entry22861431) - discovered while trying to squash [bug 266](http://sourceforge.net/p/oblivionworks/bugs/266/). Quoting:

```C++
// Instead of
#include <fstream>
std::ofstream out("file.txt")
// Do
#include <boost/iostreams/stream.hpp>
#include <boost/iostreams/device/file_descriptor.hpp>
namespace liblo {
    typedef boost::iostreams::stream< boost::iostreams::file_descriptor_sink > ofstream;
    typedef boost::iostreams::stream< boost::iostreams::file_descriptor_source > ifstream;
    typedef boost::iostreams::stream< boost::iostreams::file_descriptor > fstream;
}
liblo::ofstream out("file.txt")
````

