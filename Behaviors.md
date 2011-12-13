## The concept

We use term 'Behavior' to call algorithm of log message processing in terms of priority and goroutines. There are two types of behaviors: synchronous and asynchronous.

### Synchronous

Synchronous behavior is used to process (check constraints, exceptions, dispatch, and format) log messages in the same goroutine where the Trace/Debug/.../Critical func was called. This behavior affects app performance the most as it lags the main goroutine with logger logic. But it maintains time-order: log is produced at the same exact time the Trace/Debug/.../Critical func returns.

### Asynchronous

Asynchronous behavior is used to process message creation and message processing in two different goroutines. Trace/Debug/.../Critical put messages in a queue and a consumer goroutine fetches messages from the queue and performs the loggin. There are different asynchronous behaviors, based on the consuming algorithms.

