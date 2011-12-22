## Why?

You might ask: What is so special about the libraries. The short answer is they are designed to be used in other code, that may have its own log policy. So, if you are design a library for external use, it's great practice to expose some functions that would allow to control log configuration of the library.

The most obvious features that most library users would like to see include:

* Disabling log from a library
* Make a special config for a library
* Force a library to run its log messages in the same log files as the application
* Write library log without importing 'sealog'

## How to write a library

To write a user-friendly library which uses Sealog inside, you may use the following template:

```go
package testlibrary

import (
	log "github.com/cihub/sealog"
	logcommon "github.com/cihub/sealog/common"
	"errors"
	"io"
)

var disabledConfig *logcommon.LogConfig

func init() {
	disabled := `<sealog levels="off"/>`
	disabledConfig, _ = log.ConfigFromBytes([]byte(disabled))
	DisableLog()
}

// calculateF is a meaningless example which just imitates some 
// heavy calculation operation and performs logging inside
func CalculateF(x, y int) int {
	log.Info("Calculating F(%d, %d)", x, y)
	
	for i := 0; i < 10; i++ {
		log.Trace("F calc iteration %d", i)
	}
	
	result := x + y
	
	log.Debug("F = %d", result)
	return result
}

func DisableLog() {
	log.SetConfig(disabledConfig)
}

func SetLogConfig(conf *logcommon.LogConfig) {
	log.SetConfig(conf)
}

func SetLogWriterConfig(writer io.Writer) error {
	if writer == nil {
		return errors.New("Nil writer")
	}
	simpleConfig := log.ConfigFromWriterAndLevel(writer, logcommon.DebugLvL)
	log.SetConfig(simpleConfig)
}
```

By doing that you allow your library users to do anything they need about your library log:

* Log is disabled by default
* Specific config can be passed to the library using a 'yourLibrary.SetConfig(specialConfig)' call
* Simplified config for writer usage can be passed to the library using a 'yourLibrary.SetLogWriterConfig(writer)' call

## Demonstration

There is a demonstration of recommendations, given above in **examples/library**. There are several packages there that implement the following:

* Library package
* App that uses it with Sealog features
* App that uses it without importing Sealog