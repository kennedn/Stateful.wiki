# Pebble Original does not support custom icons
### Issue

Custom icon's do not appear when using a Pebble Original

### Reason 

Due to memory constriants on the Original Pebble, custom icons are disabled on the platform.

### Workaround

None

# Button clicks take longer than expected

### Issue

When a button is clicked on the watchapp, it takes a long time to be actioned phone-side.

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

Interally this is due to subsequent calls to `Pebble.openURL()` not being honoured in the iOS SDK. 

### Workaround

Simply reopen Stateful's settings window manually 

# Pebble App freezes when adding icon

### Issue

When submitting a request to add a large icon on iOS, a significant delay can be incurred whilst the image is processed internally.

### Reason

The custom icon feature is experimental and mileage may vary. The reason for such a large delay is not understood at present.

### Workaround

Submit a smaller icon image. Each submitted image is internally resized to 18x18 pixels, so it is advisable to submit an icon as close to these dimensions as possible.

