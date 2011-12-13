## The concept

### Receivers

We use 'receivers' term for back-end byte receivers, like log files, network channels, etc.

### Dispatchers

We use 'dispatchers' term for intermediate elements which send messages to multiple underlying receivers/dispatchers.

### Example

This is a simple example that visualizes these two concepts. Here dispatchers are green and receivers are white. Note the 'filter' dispatcher: it sends only 'critical' messages to its underlying elements.

![Dispatchers and receivers example](http://i1130.photobucket.com/albums/m540/bond_ds/DispRecExample.png)