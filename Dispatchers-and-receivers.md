## The concept
### Receivers
We use 'receivers' term for back-end byte receivers, like log files, network channels, etc.
### Dispatchers
We use 'dispatchers' term for intermediate elements which send messages to multiple underlying receivers/dispatchers.
### Example
This is a simple example that visualizes these two concepts. Here dispatchers are green and receivers are white. Note the 'filter' dispatcher: it sends only 'critical' messages to its underlying elements.

![Dispatchers and receivers example](http://i1130.photobucket.com/albums/m540/bond_ds/sealog/DispRecExample.png)

The main goal of creating such configurations is to create different groups with common format options or allowed log levels. For example, let's create an example config for the diagram above:

```xml
<sealog>
    <outputs>
        <splitter formatid="common">
            <console/>
            <file path="file.log"/>
            <network address="192.168.0.2" port="8123"/>
        </splitter>
        <filter levels="critical">
            <file path="critical.log" formatid="critical"/>
            <smtp credentialsfile="smtp.cred" address="admin@cin.io" formatid="criticalemail"/>
        </filter>
    </outputs>
    <formats>
        <format id="common" format="[%LVL] %Msg"/>
        <format id="critical" format="%Time %Date %RelFile %Func %Msg"/>
        <format id="criticalemail" format="Critical error on our server!\n    %Time %Date %RelFile %Func %Msg \nSent by Sealog"/>
    </formats>
</sealog>
```

So, here we use a 'splitter' element to group three receivers by format ('common') and other two receivers are grouped by allowed log level using a 'filter'. Note that top element 'outputs' is a splitter itself, so we could simplify the config:

```xml
<sealog>
    <outputs formatid="common">
        <console/>
        <file path="file.log"/>
        <network address="192.168.0.2" port="8123"/>
        <filter levels="critical">
            <file path="critical.log" formatid="critical"/>
            <smtp credentialsfile="smtp.cred" address="admin@cin.io" formatid="criticalemail"/>
        </filter>
    </outputs>
    <formats>
        <format id="common" format="[%LVL] %Msg"/>
        <format id="critical" format="%Time %Date %RelFile %Func %Msg"/>
        <format id="criticalemail" format="Critical error on our server!\n    %Time %Date %RelFile %Func %Msg \nSent by Sealog"/>
    </formats>
</sealog>
```

This config would practically do the same as the config above, but it is more efficient. Dispatcher diagram for this config looks like:

![Dispatcher example 2](http://i1130.photobucket.com/albums/m540/bond_ds/sealog/DispRecExample2.png)

## Details

### Currently implemented dispatchers

Config ids:

* splitter - just dispatches messages to all underlying elements
* filter - dispatches only messages that are allowed. Use 'levels' attribute to list allowed levels

### Currently implemented receivers

Config ids:

* console - standard console output
* file - file output
* rollingfile - file with "rotation"
* buffered - buffered writer

### Formatting

Formats are applied only when writing to a byte-receiver. Dispatchers inherit format identifiers if 'formatid' is not set. Dispatchers and byte-receivers override any inherited formats if 'format id' is set.

Let's use the config from example above:

```xml
<sealog>
    <outputs formatid="common">
        <console/>
        <file path="file.log"/>
        <network address="192.168.0.2" port="8123"/>
        <filter levels="critical">
            <file path="critical.log" formatid="critical"/>
            <smtp credentialsfile="smtp.cred" address="admin@cin.io" formatid="criticalemail"/>
        </filter>
    </outputs>
    <formats>
        <format id="common" format="[%LVL] %Msg"/>
        <format id="critical" format="%Time %Date %RelFile %Func %Msg"/>
        <format id="criticalemail" format="Critical error on our server!\n    %Time %Date %RelFile %Func %Msg \nSent by Sealog"/>
    </formats>
</sealog>
```

It demonstrates the inheritance/overriding features. Topmost splitter has 'common' formatid, so all of its children inherit it: console, file, network, and filter. File and smtp receivers that are inside a filter doesn't inherit it because they override it with their own format ids. But for example, if smtp didn't have a 'formatid' attribute set, then it would inherit the 'common' formatid from its parent - 'filter' dispatcher.

## Demonstration

A working demo of dispatcher/receiver functionality can be found here: **examples/outputs**