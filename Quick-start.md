Sealog has a default config and a default package-level logger, so to start you just write 2 lines of code:

```go
import log "github.com/cihub/sealog"
...
log.Info("Hello from Sealog!")
```

'Info' is just one of the log levels supported by Sealog. You can use Trace, Debug, Info, Warn, Error, Critical.

## Working example

```go
package main

import log "github.com/cihub/sealog"

func main() {
	log.Info("Hello from Sealog!")
}
```