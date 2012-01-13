## Why?

You might ask: What is so special about the libraries. The short answer is they are designed to be used in other code, that may have its own log policy. So, if you design a library for external use, it's great practice to expose functions which allow to control log configuration of the library.

The most obvious features overwhelming majority of developers would like to see include:

* Disabling log from a library
* Make a special logger for a library
* Force a library to run its log messages in the same log files as the application
* Write library log without importing 'sealog'

## How to write a library

To write a user-friendly library which uses Sealog inside, you may use the following template:

```go
var logger log.LoggerInterface

func init() {
	DisableLog()
}

func DisableLog() {
	logger = log.Disabled
}

func UseLogger(newLogger log.LoggerInterface) {
	logger = newLogger
}

func SetLogWriter(writer io.Writer) error {
	if writer == nil {
		return errors.New("Nil writer")
	}
	
	newLogger, err := log.LoggerFromWriterWithMinLevel(writer, common.TraceLvl)
	if err != nil {
		return err
	}
	
	UseLogger(newLogger)
	return nil
}

// Call this before app shutdown
func FlushLog() {
	logger.Flush()
}
```

By doing that you allow your library users to do anything they need about your library log:

* Log is disabled by default
* Specific logger can be passed to the library using a 'yourLibrary.UseLogger(...)' call
* You can enable library log without importing Sealog with a 'yourLibrary.SetLogWriter(writer)' call

## Avoid using package level funcs in libraries

Because it can result in a non-predictable behavior. Package level funcs (Trace, Debug, ... , UseConfig, ReplaceConfig, Flush, ...) are designed to be used in final applications. Use library-level logger variables like in example above.

## Demonstration

There is a demonstration of recommendations, given above in **examples/library**. There are several packages there that implement the following:

* Library package
* App that uses it with Sealog features
* App that uses it without importing Sealog