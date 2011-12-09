Sealog
=======

Sealog is a powerful and easy-to-learn logging framework that provides functionality for flexible dispatching, filtering, and formatting.
Natively written in the [Go](http://golang.org/) programming language. 

Features
------------------

* Xml configuring to be able to change logger parameters without recompilation
* Changing configurations on the fly without app restart
* Possibility to set different log configurations for different project files and functions
* Adjustable message formatting
* Simultaneous log output to multiple streams
* File writers, buffered file writers (Chunk writers)
* Rolling log (Logging with rotation)
* SMTP, TCP/UDP network writers
* Log message wrappers (JSON, XML, etc.)
* Global variables and functions for easy usage in standalone apps
* Functions for flexible usage in libraries

Quick-start
-----------

```go
import log "github.com/cihub/sealog"
...
log.Info("Hello from Sealog!")
```

Installation
------------

* If you don't have a working Go environment installed, visit the 
[Getting Started](http://golang.org/doc/install.html) document and follow the instructions
* goinstall github.com/cihub/sealog

Learning Sealog
---------------

Sealog is pretty easy to learn. It has a few main concepts and several advanced features.

Concept:

* In your code you use sealog.Trace, sealog.Debug, sealog.Info, etc. 
* To apply xml configuration, you call sealog.SetConfig
* In your xml configuration you:
  1. Filter log statements (Using log level constraints and exceptions)
  2. Choose the outputs for these statements (Output streams, dispatchers)
  3. Choose their formats (Message formats)
  4. Choose the priority strategy for logging operations (Behaviors)

So, you just add log statements to your application and then change configs depending
on the environment and performance requirements. Hence, learning Sealog is just exploring
all the features from these 4 groups.

There are examples for these 4 config sections. Each of these examples provide a detailed description
of internal algorithms and demonstrates different features. These examples are
located in packages:

* Constr Ex
* Output Ex
* Format Ex
* Behavior Ex


