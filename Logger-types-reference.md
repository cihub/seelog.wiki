Logger types are set in the top "sealog" element. The attribute name is "type".

## Synchronous

**Function:** processes log message in the same goroutine where the log func was called

**Type attribute value:** sync

**Additional attributes:** none

**Example:**

```xml
<sealog type="sync">
    ...
</sealog>
```

## Asynchronous loop

**Function:** processes log messages in a separate goroutine. Gets messages from the message queue in a 'for' loop.

**Type attribute value:** asyncloop (This is the default type, so you can just omit 'type' attribute)

**Additional attributes:** none

**Example:**

```xml
<sealog type="asyncloop">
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

**Type attribute value:** asynctimer

**Additional attributes:** 

* **asyncinterval** - timer interval (in nanoseconds)

**Example:**

```xml
<sealog type="asynctimer" asyncinterval="5000">
    ...
</sealog>
```