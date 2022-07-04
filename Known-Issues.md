# JSON input on IOS
### Issue

Keying JSON in the configuration menu on iOS can produce unexpected errors
### Reason 

The keyboard layout on iOS is such that the default double quote character is invalid when used to key JSON
### Workaround

This can be resolved by long-pressing the double quotes character on the keyboard and selecting the first alternate character:

<img src=resources/Known%20Issues/quotes.png width=300/>

# Pebble Original (Aplite) does not support custom icons
### Issue

Custom icon's do not appear when using a Pebble Original (Aplite)

### Reason 

Due to memory constraints on Aplite, custom icons are disabled on the platform.

### Workaround

None

# Button clicks take longer than expected

### Issue

When a button is clicked on the watch app, it takes a long time to be actioned phone-side.

### Reason 

Battery saving mechanics on certain android devices can put the PebbleKit environment into a low bandwidth state, causing delays in processing button clicks. 

### Workaround

Consult https://dontkillmyapp.com/ on the best way to workaround android battery saving issues for the Pebble app.


# Settings page does not reopen

### Issue

When performing any of the following actions, the settings page does not reopen:

- Add Tile
- Remove Tile
- Add Icon
- Remove Icon

### Reason

Internally this is due to subsequent calls to `Pebble.openURL()` not being honored in the iOS SDK. 

### Workaround

Simply reopen Stateful's settings window manually 

# Pebble App freezes when adding icon

### Issue

When submitting a request to add a large icon on iOS, a significant delay can be incurred whilst the image is processed internally.

### Reason

The custom icon feature is experimental and mileage may vary. The reason for such a large delay is not understood at present.

### Workaround

Submit a smaller icon image. The following specification is advised for best results:
|Param|Value|
|-----|-----|
|Width|18   |
|Height|18  |
|Color Type| RGBA|

