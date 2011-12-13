## The concept

Sealog provides functionality to change format of messages that are sent to byte receivers. Formats are set in "formats" config section, like this:

```xml
<formats>
        <format id="common" format="[%LVL] %Msg"/>
        <format id="critical" format="%Time %Date %RelFile %Func %Msg"/>
        <format id="criticalemail" format="Critical error on our server!\n    %Time %Date %RelFile %Func %Msg \nSent by Sealog"/>
    </formats>
```

Each 'format' node has an 'id' and 'format' attributes. Id is a unique identifier of the format that is used to link format to dispatchers/receivers. The 'format' attribute is used to specify the format string with special 'verbs', starting with '%' symbol. These verbs are replaced with context values or special strings when message is written to byte receiver.

To check how formats are linked to dispatchers/receivers, check the 'Formatting' part of this section: [Dispatchers-and-receivers](https://github.com/cihub/sealog/wiki/Dispatchers-and-receivers)

## Verbs list

* Message context:
  * %Level - log level (Trace, Debug, Info, Warn, Error, Critical)
  * %Lev - short log level (Trc, Dbg, Inf, Wrn, Err, Crt)
  * %LEVEL - capitalized log level (TRACE, DEBUG, INFO, WARN, ERROR, CRITICAL)
  * %LEV - short capitalized log level (TRC, DBG, INF, WRN, ERR, CRT)
  * %l - super compact log level (t, d, i, w, e, c)
  * %Msg - message text (string)
  * %FullPath - full caller file path
  * %File - caller filename only
  * %RelFile - caller path relative to the application runtime directory
  * %Func - caller function name
* Date and time
  * %Date - shortcut for ‘2006-01-02’
  * %Time - shortcut for ‘15:04:05’
  * %Date(...) - date with format, specified in parentheses. Uses standard time.Format, so check http://golang.org/src/pkg/time/format.go for identifiers list. Use it like that: "%Date(2006-01-02)" (or any other format)
* Special symbols
  * %n - newline
  * %t - tab