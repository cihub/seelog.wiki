Behaviors are set in the top "sealog" element. The behavior attribute name is "behavior".

## Synchronous

**Function:** processes log message in the same goroutine where the log func was called

**Behavior attribute:** sync

**Additional attributes:** none

**Example:**

```xml
<sealog behavior="sync">
    ...
</sealog>
```

## Asynchronous loop

**Function:** processes log messages in a separate goroutine. Gets messages from the message queue in a 'for' loop.

**Behavior attribute:** asyncloop (This is the default behavior, so you can just omit 'behavior' attribute)

**Additional attributes:** none

**Example:**

```xml
<sealog behavior="asyncloop">
    ...
</sealog>
```

```xml
<sealog>
    ...
</sealog>
```

## Asynchronous timer

**Function:** processes log messages in a separate goroutine. Gets messages from the message queue with a specified time interval.

**Behavior attribute:** asynctimer

**Additional attributes:** 

* **asyncinterval** - timer interval (in nanoseconds)

**Example:**

```xml
<sealog behavior="asynctimer" asyncinterval="5000">
    ...
</sealog>
```