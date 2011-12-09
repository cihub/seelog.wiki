## Supported log levels
* **Trace** - Pervasive information about states of all elementary constructs. Use 'Trace' for deep debugging to find a problem part of a function, to check values of temporary variables
* **Debug** - Produces detailed report on system behavior. Diagnostically helpful messages that let you find problems during development
* **Info** - General information about app work. You should use 'Info' level in your code so that you could leave it 'enabled' even in production
* **Warn** - Small errors, strange situations, failures that are automatically handled in a safe manner
* **Error** - Serious failure that affects application logic. Not fatal, however, doesn't force app shutdown
* **Critical** - Final message before app’s death
* **Off** - A special log level used to turn off logging

## Examples of log messages
* **Trace**
  * "Entered parse function validation block"
  * "Validation: entered second 'if'"
  * "Dictionary 'Dict' is empty. Using default value"
* **Debug**
  * "Web page requested: http://somesite.com Params='...'"
  * "Response generated. Response size: 10000. Sending."
  * "New file received. Type:PNG Size:20000"
* **Info**
  * "Web server restarted"
  * "Hourly statistics: Requested pages: 12345 Errors: 123 ..."
  * "Service paused. Waiting for 'resume' call"
* **Warn**
  * "Cache corrupted for file='test.file'. Reading from back-end"
  * "Database 192.168.0.7/DB not responding. Using backup 192.168.0.8/DB"
  * "No response from statistics server. Statistics not sent"
* **Error**
  * "Internal error. Cannot process request #12345 Error:...."
  * "Cannot perform login: credentials DB not responding"
* **Critical**
  * "Critical panic received: .... Shutting down"
  * "Fatal error: ... App is shutting down to prevent data corruption or loss"