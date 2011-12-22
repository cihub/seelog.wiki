## You don't pay for disabled log levels

If you have 'levels="off"' in your config, you don't get any visible effect from log statements.

### Benchmark

**Y-axis**:Time(ns)

**X-axis**:Log statements count

![Disabled](http://i1130.photobucket.com/albums/m540/bond_ds/sealog/Disabled.png)

## Different loggers

Read about different logger types here: [Logger types](https://github.com/cihub/sealog/wiki/Logger-types)

This benchmark shows you the difference in logger performance between fast async logger configurations and a really slow synchronous logging with a heavy format.

### Benchmark

**Y-axis**:Time(ns)

**X-axis**:Log statements count

**Configurations**:

_Default_:

```xml
<sealog type="asyncloop">
	<outputs>
		<file path="..."/>
	</outputs>
</sealog>
```

_Production_:

```xml
<sealog type="asynctimer" asyncinterval="1000">
	<outputs formatid="msg">
		<file path="..."/>
	</outputs>
	<formats>
		<format id="msg" format="%Msg"/>
	</formats>
</sealog>
```

_Debug (Synchronous)_:

```xml
<sealog type="sync">
	<outputs formatid="msg">
		<file path="..."/>
	</outputs>
	<formats>
		<format id="msg" format="%Ns %Level %Msg %FullPath %Func %Time %n"/>
	</formats>
</sealog>
```

![Configs](http://i1130.photobucket.com/albums/m540/bond_ds/sealog/Configs.png)


## What affects performance

* Length of log message and arguments list
* Dispatcher configuration
* Format
* Logger type (Sync/Async)

## Performance recommendations

There are several simple recommendations, that almost gives you a guarantee that log operations won't noticeably affect your business logic performance in production. So, when you are running in production:

* Don't use 'Info' (and above) messages in performance critical operations that are frequently called. Check [Log levels](https://github.com/cihub/sealog/wiki/Log-levels) wiki page.
* Don't allow log levels below 'Info' both in global constraints AND in exceptions.
* Avoid special calculations that are done just to log something. For example: log.Debug("Result=%d", calculateResult()) would of course call 'calculateResults() every time, even if Debug is totally disabled. If you really need that, use a closure: log.Debug(func() string { calculateResults() })
* Don't use too many exceptions. So it is always better to pass references to something already calculated in your log arguments lists.
* Don't use heavy formats. For example, "%Date/%Time" verbs are really heavy in terms of logging. So use "%Ns" instead. Sealog uses a pretty fast log format by default, so if you don't change it, it's okay in terms of performance.
* Use asynchronous behavior (Async timer has a minimal effect on performance)
* Never use concatenation. Use 'log.Debug("var1=%s",var1)' instead of 'log.Debug("var1=" + var1)'.

These rules are for production. In development, you can use heavy formats to make log more readable (but more laggy) and do other things that would help debugging if performance is not so critical during development.