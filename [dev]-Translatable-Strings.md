This page contains guidelines and advice for translatable strings.

1. Use American English for translatable strings. The default language is `en_US`, so all our translatable strings must be American English by default. That way, British English etc. could later be implemented as a translation by volunteers.
1. Don't mark things that can't be translated as translatable.
  `_('Wrye Bash')` does not make sense, neither does `_('UTF-8')`.
  
   However, as part of a larger string, these can of course make sense:
  `_('Wrye Bash failed to read the target INI file.')`, same with `_('The file failed to decode correctly. BashTags files must be encoded in UTF-8.')`

1. Never, **ever** include a `\n` in a translatable string!
  This can brick the generated translation files. You end up with something like this:
  
   ```pot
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
   
   ```pot
   #: bash\bash.py:452
   msgid "Wrye Bash could not find a game to manage. Please use the -o command line argument to specify the game path."
   msgstr ""
   ```
   
   In the code, this:
    ```py
    _('Please choose one:\n\n1. A banana.\n2. An apple.')
    ```
   Would be better as:
     ```py
     _('Please choose one:') + '\n\n' + _('1. A banana') + '\n' + _('2. An apple.')
     ```
   Or even better:
    ```py
    msg = [
      _('Please choose one:'),
      '',
      _('1. A banana'),
      _('2. An apple'),
    ]
    do_a_thing('\n'.join(msg))

1. Keep any wtxt (see `wrye_text.py`) formatting out of the string, so a translator doesn't accidentally change it or remove it, or simply end up confused by it.
   This:
    ```py
    _('=== %(input_file)s Results') % {'input_file': input_fname)
    ```
   Would be better as:
    ```py
    '===' + _('%(input_file)s Results') % {'input_file': input_fname)
    ```

1. String formatting:
  Use named format characters.
  This is because depending on the language, the grammar may need these bits rearranged.
  
   Example:
    ```py
    _('Apply %s to %s?') % (tweak_file, target_file)
    ```
   In a made up pirate language, say this translates to:
    ```pot
    msgstr "Should ye be going to change %s by applying the %s?"
    ```
   Notice the order of `target_file` and `tweak_file` are different, but the translator has no way of changing the order of the formatting arguments they get.
  It can only be changed in the code. So instead, you should use:
    ```py
    _('Apply %(tweak_name)s to %(target_name)s?') % {'tweak_name': tweak_file, 'target_name': target_file}
    ```
   This way, the translator can specify the string as:
    ```py
    'Should ye be going to change %(target_file)s by applying the %(tweak_file)s?'
    ```
   Even if there's only a single specifier in the string, named specifiers *still* have advantages: they give a bit more context to translators and make it easy to add a second specifier to an existing string.
   
   For non-translatable strings, always use f-strings.

1. Use `…` (the Unicode ellipsis) instead of `...`. Renders slightly better and reads better for people with screen readers.
  Weblate will also bug you about this if you forget :)

1. Don't include anything that might feasibly change (e.g. CLI argument names, config file names, etc.). *Especially* not URLs!
  Instead, pass format specifiers for them.
  This:
    ```py
    _('You can also use the -o command line argument or '
      'bash.ini to specify the path manually.')
    ```
   Would be better as:
    ```py
    _('You can also use the %(cli_game_detect)s command line '
      'argument or %(bash_config_file)s to specify the path '
      'manually.')
    ```

1. Use "Wrye Bash", not "Bash" or "WB". Makes it clear to translators and lets Weblate's glossary work :)