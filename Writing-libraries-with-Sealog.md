## Why?

You might ask what is so special about the libraries. The short answer is: they are designed to be used in other code, that may have its own log politics. So, if you are writing a library, you should expose some functions that would allow to control log configuration of the library.

The most obvious features that most library users would like to see include:

* Disabling log from a library
* Make a special config for a library
* Force a library to run its log messages in the same log files as the application

All of these features are possible because Sealog allows multiple configs. Read [Using multiple loggers](https://github.com/cihub/sealog/wiki/Using-multiple-loggers) section for details.

## How to write a library

To write a user-friendly library which uses Sealog inside, you have to do three things thing manually:

* Expose a 'SetConfig' function (or a func with any other name with the same meaning), that would call 'log.SetConfig' inside.
* Expose a 'EnableLogToWriter(writer io.Writer)' (or a func with any other name with the same meaning), that would call 'log.ConfigForCompatibility(writer, sealog/common.DebugLvl)' and load that config using 'log.SetConfig'. NOTE: Debug can be changed on any other level you think should be used by default for logging into external writers. Log levels are declared in the "sealog/common" package. ([Compatibility config](https://github.com/cihub/sealog/wiki/Compatibility-config))
* Disable log by default (load a "<sealog levels="off"/>" config in init() or somewhere like that)

By doing that you allow your library users to do anything they need about your library log:

* If they need to disable it - they just don't do anything. And disabling by default should be done because users may not know that your library is able to log something, so not to create side effects, library log should be enabled on purpose.
* If they want a special config for the library and they have Sealog imported - they create a special config and call 'yourLibrary.SetConfig(specialConfig)' func
* If they want your library to use the same config as the application - they just call 'yourLibrary.SetConfig(yourConfig)'
* If they don't know anything about Sealog and don't want to import it or learn anything about it, but they would like to put library log into some io.Writer (maybe they are using another log system or something like that) - they call 'yourLibrary.EnableLogToWriter(...)'

So, by providing these two simple funcs and disabling log by default, you provide most users all the necessary things about controlling your library's log.

## Demonstration

There is a demonstration of recommendations, given above in **examples/library**. There are several packages there that implement the following:

* Library package
* App that uses it with Sealog features
* App that uses it without importing Sealog

Both apps enable library log. The 'disabled by default' feature is not demonstrated, because it is obvious.