## The concept

We use term 'Behavior' to call algorithm of log message processing in terms of priority and goroutines. There are two types of behaviors: synchronous and asynchronous.

### Synchronous

Synchronous behavior is used to process (check constraints, exceptions, dispatch, and format) log messages in the same goroutine where the Trace/Debug/.../Critical func was called. This behavior affects app performance the most as it lags the main goroutine with logger logic. But it maintains time-order: log is produced at the same exact time the Trace/Debug/.../Critical func returns.

### Asynchronous

Asynchronous behavior is used to process message creation and message processing in two different goroutines. Trace/Debug/.../Critical put messages in a queue and a consumer goroutine fetches messages from the queue and performs the loggin. There are different asynchronous behaviors, based on the consuming algorithms.

* **Async loop** - processes the queue in a 'for' loop without any additional timeouts. Is a trade-off between sync and async timer behaviors as it doesn't block the caller goroutine, but doesn't make any pauses between consuming and processing messages, so may load application a bit if there are too many messages in the queue.
* **Async timer** - consumes queue messages with a specified interval. This behavior is the most lightweight in terms of application load, because the frequency of logger operations is strictly limited by the interval parameter. However, be careful not to make this interval too big. Main rule: the average interval of messages producing should be less than the average interval of messages consuming. If this rule is not followed, the logger would accumulate too many messages in the queue and when the queue size exceeds limits - a 'flush' would be performed, causing a performance lag.