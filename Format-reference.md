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
  * %Ns - time.Now().UnixNano()
  * %Date - shortcut for ‘2006-01-02’
  * %Time - shortcut for ‘15:04:05’
  * %Date(...) - date with format, specified in parentheses. Uses standard time.Format, so check http://golang.org/src/pkg/time/format.go for identifiers list. Use it like that: "%Date(2006-01-02)" (or any other format)
* Special symbols
  * %n - newline
  * %t - tab