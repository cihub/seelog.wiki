## File

**Function:** writes received messages to a file

**Element name:** file

**Allowed attributes:** 

* formatid - format that will be used by this receiver
* path - path to the log file

**Example:**

```xml
<sealog>
    <outputs>
        <file path="log.log"/>
    </outputs>
</sealog>
```