Sealog is designed to be exceptionally handy. Its default config and package-level logger are ready-to-use, so to start you need just 2 lines of code:

```go
package main

import log "github.com/cihub/sealog"

func main() {
	log.Info("Hello from Sealog!")
}
```

'Info' is just one of the log levels supported by Sealog. You can also use Trace, Debug, Info, Warn, Error, Critical levels.

## Loading config

Most wiki sections cover different Sealog tuning using a config. There are several funcs in the 'sealog' package that help you create and load a config.

```go
conf, err := log.ConfigFromBytes([]byte(testConfig.logConfig))
	
if err != nil {
	return err
}
	
log.SetConfig(conf)
```

There are also 'ConfigFromFile' and 'ConfigForCompatibility' funcs. The former is obvious, the latter is described here: [Compatibility config](https://github.com/cihub/sealog/wiki/Compatibility-config)