Often you want to strip symbols from your final binary executable file to save space after a program has been debugged and to limit dynamically bound symbols.

For example you can do it this way: 

```
go build -ldflags '-s'
```

## Seelog and stripped symbols

You can use Seelog with such binaries, but because of the fact that you can't get method/file caller info from the binary there will be some effects:

* All exceptions are ignored, only global constraints are used.
* Format verbs that use file/func name will print errors to log outputs.

## Recommendations

* Use a special logger config for binaries with stripped symbols.
* In the config, avoid exceptions and format verbs that use file/func name.