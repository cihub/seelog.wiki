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
conf, err := log.ConfigFromFile("sealog.xml")
	
if err != nil {
	return err
}
	
log.UseConfig(conf)
```

There are also 'ConfigFromBytes' and 'ConfigFromWriterAndLevel' funcs. The former is obvious, the latter is used to write log to an io.Writer and avoid creating Sealog xml configs.

NOTE: You can run 'UseConfig' at any time. Configurations switching is described here: [Changing config on the fly](https://github.com/cihub/sealog/wiki/Changing-config-on-the-fly)

## Flush

Used to process all messages left in the log message queue and flush all data to the buffered writers. Use this before the app shutdown not to lose any log data.