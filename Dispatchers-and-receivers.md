## The concept

### Receivers

We use 'receivers' term for back-end byte receivers, like log files, network channels, etc.

### Dispatchers

We use 'dispatchers' term for intermediate elements which send messages to multiple underlying receivers/dispatchers.

### Example

This is a simple example that visualizes these two concepts. Here dispatchers are green and receivers are white. Note the 'filter' dispatcher: it sends only 'critical' messages to its underlying elements.

![Dispatchers and receivers example](http://i1130.photobucket.com/albums/m540/bond_ds/DispRecExample.png)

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
            <smtp credentialsfile="smtp.cred" address="admin@cin.io" formatid="criticalemail"/>
        </filter>
    </outputs>
    <formats>
        <format id="common" format="[%LVL] %Msg"/>
        <format id="critical" format="%Time %Date %RelFile %Func %Msg"/>
        <format id="criticalemail" format="Critical error on our server!\n    %Time %Date %RelFile %Func %Msg \nSent by Sealog"/>
    </formats>
</sealog>
```