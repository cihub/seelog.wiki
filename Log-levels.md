## Supported log levels
* **Trace** - Pervasive information about states of all elementary constructs. Use 'Trace' for deep debugging to find a problem part of a function, to check values of temporary variables
* **Debug** - Produces detailed report on system behavior. Diagnostically helpful messages that let you find problems during development
* **Info** - General information about app work. You should use 'Info' level in your code so that you could leave it 'enabled' even in production. 'Info' log messages are helpful for sysadmins, support team, etc
* **Warn** - Small errors, strange situations, failures that are automatically handled in a safe manner.
* **Error** - Serious failure that affects application logic. Not fatal, however, doesn't force app shutdown.
* **Critical** - Final message before app’s death
* **Off** - No messages at all
