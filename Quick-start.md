Sealog has a default config and default package-level logger, so to start you just write 2 lines of code:

```go
package main

import log "github.com/cihub/sealog"

func main() {
	log.Info("Hello from Sealog!")
}
```

'Info' is just one of the log levels supported by Sealog. You can also use Trace, Debug, Info, Warn, Error, Critical levels.