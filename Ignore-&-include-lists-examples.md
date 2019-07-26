### Ignore all _.disabled_ files
```
S:FILE_IGNORE_LIST <
   **/*.disabled
>
```

**/ - Any folder

*.disabled - Any file that has the extension .disabled

Examples files this pattern would match:
* foobar.disabled
* foobar.bing.disabled

Example files this pattern would **not** match:
* foobar.disabled.bing
* foobar.jar

### Ignore all files with _dangerous_ somewhere in the name
```
S:FILE_IGNORE_LIST <
   **/*dangerous*
>
```

**/ - Any folder

*dangerous* - Any file that has dangerous somewhere in its name

Examples files this pattern would match:
* foobar-is-dangerous.jar
* dangerous-file.cfg
* thisfileisdangerousyo.jar
* this-dangerous-file-should-be-ignored.jar

Example files this pattern would **not** match:
* foobar.dangggerous.jar
* foobar.disabled.bing
* foobar.jar

### Ignore the file _bobs-mod.jar_ in the _mods_ folder
```
S:FILE_IGNORE_LIST <
   mods/bobs-mod.jar
>
```

mods/ - Specifically the mods folder (not sub folders)

bobs-mod.jar - Specifically the file that has the name bobs-mod.jar

Examples files this pattern would match:
* mods/bobs-mod.jar

Example files this pattern would **not** match:
* config/bobs-mod.jar
* mods/bobs-cool-mod.jar
* mods/things/bobs-mod.jar