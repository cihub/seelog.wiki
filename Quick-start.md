Sealog is designed to be exceptionally handy. Its default config and package-level logger are ready-to-use, so to start you need just 2 lines of code:

```go
package main

import log "github.com/cihub/sealog"

func main() {
    defer log.Flush()
    log.Info("Hello from Sealog!")
}
```

'Info' is just one of the log levels supported by Sealog. You can also use Trace, Debug, Info, Warn, Error, Critical levels.

## Loading config

Most wiki sections cover Sealog tuning using a config. There are several funcs in the 'sealog' package that help you create and load the config.

```go
logger, err := log.LoggerFromFile("sealog.xml")
	
if err != nil {
	return err
}
	
log.ReplaceLogger(logger)
```

There are also 'LoggerFromBytes' and 'LoggerFromWriterAndLevel' funcs. The former is obvious, the latter is used to write log to an io.Writer and avoid creating Sealog xml configs.

NOTE: You can run 'ReplaceLogger' at any time. Configurations switching is described here: [Changing config on the fly](https://github.com/cihub/sealog/wiki/Changing-config-on-the-fly)

## Flush

Used to process all messages left in the log message queue and flush all data from buffered writers. Use this before the app shutdown not to lose any log data.

## ReplaceLogger and UseLogger

Both funcs change the package level variable responsible for current logger. This variable is used in package level funcs 'Trace', 'Debug', etc.

The former correctly closes the previous logger (flushing all data to avoid data loss) and then replaces the old one with the new one. This is the most recommended func when you change one configuration to another.

The latter only flushes the previous logger (without closing it) and then replaces the old one with the new one. This func should be used when you 'switch' between loggers and you don't need to close any of them when changing.
