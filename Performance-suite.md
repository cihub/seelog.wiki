## About the performance suite

SeaLog performance suite measures time taken by different logging operations (using different output writers, with different configs and formats) and compares it to time taken by typical operations, such as file IO, fmt.Println, etc.

So this is not a strict benchmark, but it provides you with a visualization of Sealog performance parameters, so that developers could understand how it affects performance of their applications in different conditions. 

To provide even more clarity, we would use some real situations as prototypes for tests, like reading a web page from disk (in a web server) and then logging something about it, so that you can actually feel how it could affect your web server performance. Moreover, each test has a ‘complexity’ parameter (would be explained later), which would help you decide, whether “okay, 5 log messages for each web-request is fine”, but “500 log messages for each web-request is not acceptable”.

## The code

The suite code is located in **sealog/test/perf**. It is not goinstallable and is a standalone app which uses Sealog externally. But actually you don't need to dive deep into it as we are going to briefly describe our tests here.

### What do we compare to Sealog

Some standard IO operations:

* Writing to file
* Reading from file
* Writing to console

Real use-cases:

* Reading a 100kb web page from disk and writing it to some io.Writer
* Image upload: writing 4Mb file to disk
* Audio download: reading a 10Mb file from disk

### How do we run tests

Each benchmark does the following things:

* Prepare test scenario (e.g. 'Image upload'): files cleanup, reading first time (so that OS would cache it), etc.
* Prepare logger: load config, write one test message, so that all files are opened and cached in OS
* Start measuring time
* Perform test scenario
* Perform logging
* Stop measuring

To get average results, these actions are repeated in a loop and then an average is taken. 

You can ask why do we do these 'reading first time', 'write one test message' in our preparations instead of just creating files? Because in practice the first write/read takes longer time (OS level, we cannot influence that) and we don't want this 'first write/read' effect in our statistics, because we want to see how Sealog affects performance in normal conditions, when all the files are created, all is set up and running

### What sealog configs do we use

You've noticed the 'Prepare logger: load config' point in the previous section. Actually, we have a lot of configurations that we compare to each other. Our file where we list all the compared configs is about ~2000 lines of code, so we definitely won't list them here.

For details on all of these configs, you should check any of the performance reports, located at the [Downloads](https://github.com/cihub/sealog/downloads) page.

## Significant performance tests

### You only pay for enabled log levels

That means that if you have lots of 'Debug' messages and the minimal log level is set to 'Info' - all of these 'log.Debug' calls won't have any effect. Actually, 'log.Debug' starts with a 

```go
if isDebugEnabled {
```

,so even a 100 log statements are just 100 'if' instructions - won't make any effect.

**TODO:Put charts and results here**

### Sealog.Debug vs fmt.Println

We prepared conditions for a fair fight: 

* "[%Msg]" format and <console/> output for logger
* The same message written

**TODO:Put charts and results here**

### Log messages with parameters are heavier

So, 'log.Debug("Test")' is significantly less performance hitting than 'log.Debug("Test:%s", someVar)'
This code explains all:

```go
if len(params) != 0 {
	logString = fmt.Sprintf(format, params...)
} else {
	logString = format
}
```

The 'fmt.Sprintf' is a pretty heavy operation in context of performance. So, for example, if you are doing a lot of 'Trace' calls in some performance critical funcs, you'd better avoid using arguments everywhere. Use them if you really need them for debugging.

Now, the obvious results:

**TODO:Put charts and results here**

**First test:** concatenation

### A real test

Okay, now let's test that Sealog can really be used in production. Let's pretend we have a high-load web-server which processes 10000 requests per second. Let's use a simple case: the server always reads the requested web-page from disk (size=200kb) and returns it. For simplicity we will use test case "Read200kbX10000" that imitates the work of such a server for one second.

Let's test several things:

**Disabled log levels don't affect**

Let's add 1, 5, 10 'Debug' statements for each request. So we process 10000 requests and perform 10000, 50000, 100000 messages logging. Let's see that these 100000 log statements doesn't make any noticeable effect:

**TODO:Put charts and results here**

**Use 'Info' in production. But not frequently**

One of the performance recommendations is to avoid using 'Info' in funcs that are really frequently called. Instead, use 'Info' to gather statistics or when system state changes.

In our example it would be totally okay to log statistics every second. So this is one 'Info' message with detailed report per 10000 requests. Let's see the effect:

**TODO:Put charts and results here**

### Behaviors comparison

Let's look at different behaviors performance results:

**TODO:Put charts and results here**

### Receivers comparison

Let's look at different receivers performance results:

**TODO:Put charts and results here**

Explanation:

TODO...