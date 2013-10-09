Seelog tries to provide you with the most popular receiver options like: file (simple/rolling), console, network connection, etc.

But sometimes you run into a situation where you either have non-seelog logging system and want to use them together (e.g. AppEngine) or you want to implement another receiver (e.g. syslog).

To provide you with the possibility to implement another receiver or create an adapter for another logging system, seelog has different custom functions and techniques.

## Custom scenarios

There are different scenarios with custom receivers/adapters and seelog provides different methods for each of them.

### Scenario 1: seelog as a proxy

This is the scenario when you use seelog in all your code, but under some circumstances, want to just redirect all its output to another logging system. For example, you'd like to leave seelog calls there to be able to return to its functionality later, but currently you would like to just use it as a proxy.

There are two sub-cases of this scenario:

#### Scenario 1.1: Proxy to a simple writer

In this scenario, you redirect all seelog output to something really simple, that can be fully described by the io.Writer interface. For such cases, you should use ```seelog.LoggerFromWriterWithMinLevelAndFormat```. It takes an io.Writer, format, and a minimal log level as the only parameters. Minimal log level gives you the possibility to have production/development builds with minimal level set to 'info' or 'trace' accordingly.

**Usage example:**

In this example we have a simple io.Writer and just proxy all seelog output to it. Here we emulate the 'production' situation, so minimal level is set to 'info'.

```go
package main

import (
	"fmt"
	seelog "github.com/cihub/seelog"
)

type SomeWriter struct{}

func (sw *SomeWriter) Write(p []byte) (n int, err error) {
	fmt.Println(string(p))
	return len(p), nil
}

func main() {
	log, err := seelog.LoggerFromWriterWithMinLevelAndFormat(&SomeWriter{}, seelog.InfoLvl, "%Ns [%Level] %Msg")
	if err != nil {
		panic(err)
	}
	defer log.Flush()
	log.Debug("Test")
	log.Info("Test2")
}
```

Output:

```
1381334355481209992 [Info] Test2
```

#### Scenario 1.2: Proxy to a more complex log system

This scenario is similar to the previous one, but here you need to log to a logging subsystem that has its own levels, rules, or special actions.

In this situation you use ```LoggerFromCustomReceiver``` that takes a custom receiver which implements ```seelog.CustomReceiver``` interface.

**Usage example:**

Let's pretend that we use a logging subsystem that logs using 3 log levels and a function info:

```go
type SomeLogger struct{}

func (sw *SomeLogger) Debug(fromFunc, s string) {
	fmt.Printf("DEBUG from %s: %s\n", fromFunc, s)
}
func (sw *SomeLogger) Info(fromFunc, s string) {
	fmt.Printf("INFO from %s: %s\n", fromFunc, s)
}
func (sw *SomeLogger) Error(fromFunc, s string) {
	fmt.Printf("ERROR from %s: %s\n", fromFunc, s)
}
```

Now we want to proxy seelog to it somehow. So we need to redirect seelog.Trace + seelog.Debug to SomeLogger.Debug, seelog.Info to SomeLogger.Info, and seelog.Warn + seelog.Error + seelog.Critical to SomeLogger.Error. Also we want to pass the caller function information.

To do this we create a custom receiver which implements ```seelog.CustomReceiver``` and proxies everything to ```SomeLogger``` in a way that is required:

```go
type SomeCustomReceiver struct {
	l *SomeLogger
}

func (ar *SomeCustomReceiver) ReceiveMessage(message string, level seelog.LogLevel, context seelog.LogContextInterface) error {
	switch level {
	case seelog.TraceLvl:
		fallthrough
	case seelog.DebugLvl:
		ar.l.Debug(context.Func(), message)
	case seelog.InfoLvl:
		ar.l.Info(context.Func(), message)
	case seelog.WarnLvl:
		fallthrough
	case seelog.ErrorLvl:
		fallthrough
	case seelog.CriticalLvl:
		ar.l.Error(context.Func(), message)
	}
	return nil
}

/* NOTE: NOT called when LoggerFromCustomReceiver is used */
func (ar *SomeCustomReceiver) AfterParse(initArgs seelog.CustomReceiverInitArgs) error {
	return nil
}
func (ar *SomeCustomReceiver) Flush() {

}
func (ar *SomeCustomReceiver) Close() error {
	return nil
}

func main() {
	log, err := seelog.LoggerFromCustomReceiver(&SomeCustomReceiver{&SomeLogger{}})
	if err != nil {
		panic(err)
	}
	defer log.Flush()
	log.Debug("Test")
	log.Info("Test2")
}
```

Output:

```
DEBUG from main.main: Test
INFO from main.main: Test2
```
