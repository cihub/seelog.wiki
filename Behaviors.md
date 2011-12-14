## The concept

We use term 'Behavior' to call algorithm of log message processing in terms of priority and goroutines. There are two types of behaviors: synchronous and asynchronous.

### Synchronous

Synchronous behavior is used to process (check constraints, exceptions, dispatch, and format) log messages in the same goroutine where the Trace/Debug/.../Critical func was called. This behavior affects app performance the most as it lags the main goroutine with logger logic. But it maintains time-order: log is produced at the same exact time the Trace/Debug/.../Critical func returns.

### Asynchronous

Asynchronous behavior is used to process message creation and message processing in two different goroutines. Trace/Debug/.../Critical put messages in a queue and a consumer goroutine fetches messages from the queue and performs the loggin. There are different asynchronous behaviors, based on the consuming algorithms.

* **Async loop** - processes the queue in a 'for' loop without any additional timeouts. Is a trade-off between sync and async timer behaviors as it doesn't block the caller goroutine, but doesn't make any pauses between consuming and processing messages, so may load application a bit if there are too many messages in the queue.
* **Async timer** - consumes queue messages with a specified interval. This behavior is the most lightweight in terms of application load, because the frequency of logger operations is strictly limited by the interval parameter. However, be careful not to make this interval too big. Main rule: the average interval of messages producing should be less than the average interval of messages consuming. If this rule is not followed, the logger would accumulate too many messages in the queue and when the queue size exceeds limits - a 'flush' would be performed, causing a performance lag.

## Flush

We recommended a rule for async loop interval tuning: the average interval of messages producing should be less than the average interval of messages consuming. But how do you know whether you set it correct and flushes don't happen? This is pretty simple: Sealog will write a following message to the stdout (Sealog uses stdout to output its internal errors, messages, etc.): "Sealog queue overflow. Flushing." So if you are tuning your async timer interval and want to see whether it is not too big and queue is not overflowing - check the flushes messages from Sealog in your stdout.

## Recommendations

### Synchronous behavior

First of all, we don't recommend you to use sync behavior in production. Actually, we don't recommend using anything but async timer behavior in production. So these use cases are all for development stage:

* You use your log near other output funcs and you want to see output in right order
* You are debugging your app using log traces so you want all the errors, panics, messages, etc. - to appear in right order
* You measure performance, so for correct benchmarks you want everything to be executed in one goroutine
* Any other development cases where the execution order is important and log processing in other goroutine is not okay

NOTE: Actually, in most real cases you don't need synchronous behavior. It is made for rare specific cases and it is the slowest one, so analyze whether you need it for development. And believe us, you do not need it in production ever.

### Asynchronous loop behavior

This is the most common behavior, it is enabled by default. You should use it in most cases of development and you can use it in production, if you are not generating tons of log messages during performance critical operations. In the latter case you should try a more recommended option: async timer behavior.

NOTE: We want you to understand that in most normal situations, where you follow our log level recommendations ([Log levels](https://github.com/cihub/sealog/wiki/Log-levels)), the difference between async loop and async timer won't be significant. So in 99% async loop could be used and that's why it is the default behavior set. 

### Asynchronous timer behavior

This is the special behavior for high-load production, because it limits the log processing operations frequency, thus makes log performance effect predictable (the best option for production). As said above, in 99% normal cases you don't need it. But if your application is specific and you really need to limit the amount of log operations per second, this is your choise.

NOTE: Remember that timer interval should be set so that the average log messages processing frequency is more than the average log producing frequency.

## Demonstration

Take a look at our behaviors example: **examples/behavior**

The main test code here is:

```go
	start := time.Nanoseconds()
	for i:=0; i < 30; i+=2 {
		fmt.Printf("%d\n", i)
		log.Trace(longMessage)
		log.Debug("%d", i + 1)
	}
	end := time.Nanoseconds()
	dur := end - start
	fmt.Printf("Test took %d ns\n", dur)
```

The outputs configuration dispatch trace to a file and debug - to console:

```xml
<outputs>
	<filter levels="trace">
		<file path="log.log"/>
	</filter>
	<filter levels="debug">
		<console />
	</filter>
</outputs>
```

So on the console we will only see numbers printed by printf and numbers printed by log debug. Trace func just outputs big log messages to a file to create a laggy operation to feel the difference between behaviors.

Now let's see the difference in behaviors:

### Sync behavior

**Output**

```text
Sync test
1323855125305580000 [Debug] 1
2
1323855125306381000 [Debug] 3
4
1323855125306625000 [Debug] 5
6
...
1323855125309802000 [Debug] 23
24
1323855125310372000 [Debug] 25
26
1323855125310559000 [Debug] 27
28
1323855125310749000 [Debug] 29
Test took 5534000 ns
```

**Explanation:** 

* Strict order (Look at numbers sequence)
* Lower application logic performance (5534000 ns)
* Log messages appear immediately

### Async loop

**Output**

```text
Async loop test
0
2
4
6
8
1323855125312089000 [Debug] 1
10
12
14
1323855125312295000 [Debug] 3
16
18
20
22
24
26
1323855125313583000 [Debug] 5
28
Test took 2103000 ns
1323855125313877000 [Debug] 7
1323855125314066000 [Debug] 9
1323855125314684000 [Debug] 11
1323855125314862000 [Debug] 13
1323855125315035000 [Debug] 15
...
1323855125316549000 [Debug] 23
1323855125316628000 [Debug] 25
1323855125316706000 [Debug] 27
1323855125316988000 [Debug] 29
```

**Explanation:** 

* Not strict order
* Higher application logic performance (2103000 ns)
* Log messages appear with a small delay

### Async timer (Interval = 5 microseconds)

**Output**

```text
Async timer test
0
2
4
6
...
20
1323857988142199000 [Debug] 1
22
24
26
28
Test took 1056000 ns
1323857988142704000 [Debug] 3
1323857988143893000 [Debug] 5
1323857988144213000 [Debug] 7
...
1323857988148460000 [Debug] 25
1323857988148774000 [Debug] 27
1323857988149520000 [Debug] 29
```

**Explanation:** 

* Not strict order
* Top application logic performance (1056000 ns)
* Most log messages started to appear when test was already over