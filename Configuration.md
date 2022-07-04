The `Stateful` settings page is split up into several distinct sections, most of these sections are concerned with keying data that will be used in the watch app and to perform REST calls. 

- [Global](#global)
  - [Example](#example)
- [Tile](#tile)
  - [Example](#example-1)
- [Button](#button)
  - [Example](#example-2)
- [Button [Action]](#button-action)
  - [Example](#example-3)
- [Button [Status]](#button-status)
  - [Example](#example-4)
- [Debug Logging](#debug-logging)
  - [Example](#example-5)
- [JSON Manager](#json-manager)
- [Icon Manager](#icon-manager)
  - [Example](#example-6)

# Global 

The global section contains top level fields that affect every tile or modify general app behavior in some way.

![](resources/Configuration/section_global.png)


|Field        |Type|Description|
|-------------|-------------|-----------|
|Default Index|`select`     |Defines which menu item is highlighted on app open|
|Open Default |`bool`    |Starts inside the highlighted menu item on app open |
|<div id=per-tile-globals></div>Per Tile Globals|`bool`|Change whether Base URL and Global Headers are set globally or per tile|
|Base URL     |`string`     |All other `URL` definitions in later sections have this value prepended (Visible when [Per Tile Globals](#per-tile-globals) set to `false`) |
|Global Headers      |`Object`     |Values are combined with any other `header` definition in later sections (Visible when [Per Tile Globals](#per-tile-globals) set to `false`)|

## Example

![](resources/Configuration/section_global_example.png)


# Tile

The tile section contains fields that allow for the keying of one or more tile objects:

![](resources/Configuration/section_tile.png)

|Field          |Type|Description|
|-------------|-------------|-----------|
|Tile Selection|`select`   |Selects which tile to edit. Also controls tile  addition and deletion|
|Name        |`string`   |The display name of the tile in app|
|Base URL     |`string`     |`URL` definitions inside the scope of this tile will have this value prepended (Visible when [Per Tile Globals](#per-tile-globals) set to `true`) |
|Common Headers      |`Object`     |Values are combined with any other `header` definition in the scope of this tile (Visible when [Per Tile Globals](#per-tile-globals) set to `true`)|
|Color        |`color` |The primary color of the tile|
|Highlight    |`color`    |The secondary color of the tile|
|Icon    |`select`   |The display icon of the tile in app|

## Example


![](resources/Configuration/section_tile_example.png)

> **_NOTE:_** The `Tile Selection` field has two special functions, `Add Tile` and `Remove Tile`. On iOS the settings page must be re-opened manually after triggering each function (see [iOS Known Issues](Known%20Issues#settings-page-does-not-reopen)).



# Button

The button section contains fields that allow for the keying of 6 individual buttons per tile. Each button entry contains fields that describe how their REST call operates and how they appear in app.

![](resources/Configuration/section_button.png)


|Field          |Type|Description|
|-------------|-------------|-----------|
|Button Selection|`select`   |Selects which button to edit|
|Button Type|`select`   |Controls the type of REST call that will be made by this button (see below) |
|Name        |`string`   |The display name of the button in app|
|Icon    |`select`   |The display icon of the button in app|

Depending on the value of `Button Type`, additional sections will appear and require keying :


|Button Type  |Additional Sections        |Description|
|-------------|-------------|-----------|
|[Local](JSON%20Protocol#local-type)        |[`Action`](#Button-[Action])            |Sends a HTTP request to an endpoint|
|[Status Only](JSON%20Protocol#status-only-type)  |[`Status`](#Button-[Status])             |Sends a HTTP request to an endpoint and process response data to determine state |
|[Stateful](JSON%20Protocol#stateful-type)     |[`Action`](#Button-[Action]) [`Status`](#Button-[Status])            |Combines the functionality of the `Local` and `Status Only` types. Changes an endpoints state via a `Local` HTTP request and then processes the response data of a `Status` HTTP request to determine state |
|[Disabled](JSON%20Protocol#disabled-type)|N/A            |Disables the buttons functionality|
> **TIP**: Click a link in the `Button Type` Column to be taken to more detailed information on each type

## Example
![](resources/Configuration/section_button_example.png)


# Button [Action]

The action section contains fields that define a simple HTTP request. No response checking is performed, responses with a HTTP status code `< 400` are assumed to have succeeded.

![](resources/Configuration/section_button_action.png)

|Field          |Type|Description|
|-------------|-------------|-----------|
|Method       |`select`     |XHR Method |
|URL          |`string`     |Partial or full url, see `Base URL` in the [global section](#global)|
|Headers      |`Object`     |Optional headers to send alongside data, combined with `Headers` in the [global section](#global)|
|Data        |`Objects[]` or `Object`  |One or more JSON objects to send to the endpoint|

The buttons behavior will change based on the number of JSON objects provided in the `Data` field:

| Number | Side Effects |
|------  |-----------|
|1       | None, simply calls an XHR request|
|2       | Each JSON object will be used in a round robin fashion<br>when index 0 fires, a <font style='color:#00AA00;'>green</font> background will display on watch,<br>when index 1 fires, a <font style='color:#FF0055'>red</font> background will display on watch|
|3+      |Each JSON object will be used in a round robin fashion|

> **TIP:** See [Local Type](JSON%20Protocol#Local-Type) in the JSON Protocol documentation for example JSON objects


## Example

![](resources/Configuration/section_button_action_example.png)

# Button [Status]
The status section contains fields that define a HTTP request and how to treat the response of the HTTP request. As with the Action section, responses with a HTTP status code `< 400` are assumed to have succeeded.

![](resources/Configuration/section_button_status.png)

|Key          |Expected type|Description|
|-------------|-------------|-----------|
|Method       |`select`     |XHR Method |
|URL          |`string`     |Partial or full URL, see `Base URL` in the [global section](#global)|
|Headers      |`Object`     |Optional headers to send alongside data, combined with `Headers` in the [global section](#global)|
|Data        |`Objects[]` or `Object`  |One or more JSON objects to send to the endpoint|
|variable  | `string` |A variable to extract from the response data, use dot and/or array notation to descend into a nested object|
|good | `var` | If this matches the extracted `Variable`, display green background on watch|
|bad | `var` | If this matches the extracted `Variable`, display red background on watch|
> **TIP:** See [Stateful Type](JSON%20Protocol#Stateful-Type) in the JSON Protocol documentation for example JSON objects


</br>The buttons behavior will change based on the number of elements provided in the `Data` field:

| Number | Side Effects |
|------  |-----------|
|1       | None|
|2       | Each JSON object will be used in a round robin fashion|

## Example

![](resources/Configuration/section_button_status_example.png)

# Debug Logging
The debug logging section can be used to debug the HTTP requests being made from within the application. When enabled, any HTTP logs produced in app on the back of button clicks (since last submit) will become available to view in the configuration menu.

![](resources/Configuration/section_debug.png)

## Example

![](resources/Configuration/section_debug_example.png)

# JSON Manager

The JSON Manager can be used to export the current tile configuration or import previously saved configuration. See [JSON Protocol](JSON%20Protocol) for detailed information on the construction of this object.

> **TIP**: Once you are happy with your configuration, it's advisable to take a backup by copying the JSON input field out into a file

![](resources/Configuration/section_json_example.png)

|Field        |Type|Description|
|-------------|-------------|-----------|
|JSON|`input`     |A JSON representation of the currently loaded tile config, can be overwritten with backup config|
|Import |`button`    |Attempts to import whatever config is present in the `JSON` field|


# Icon Manager

The Icon manager is an **_experimental feature_** that allows for the import of external icons, extending the [default list of available icons](JSON%20Protocol#icon-keys).

The specified URL must resolve to a .PNG file. The following specification is advised for best results:
|Param|Value|
|-----|-----|
|Width|18   |
|Height|18  |
|Color Type| RGBA|


![](resources/Configuration/section_icon.png)
|Field        |Type|Description|
|-------------|-------------|-----------|
|Custom Icons|`select`     |Selects which icon to view. Also controls icon  addition and deletion|
|Name|`input`     |A friendly name for a given icon, will appear in `Icon` fields in other sections|
|URL|`input`     |A URL that should resolve to a PNG image|
|Submit |`button`    |Submits a request to import the PNG file defined in the `URL` field|


> **_NOTE:_** The `Custom Icons` field has two special functions, `Add Icon` and `Remove Icon`. On iOS the settings page must be re-opened manually after triggering each function (see the [known issue](Known%20Issues#settings-page-does-not-reopen)).
> 
> **_NOTE:_** The `Icon Manager` section does not appear on Pebble Original (Aplite) devices (see the [known issue](Known%20Issues#pebble-original-aplite-does-not-support-custom-icons)).

## Example

After selecting "Add Icon" in the `Custom Icons` selection menu, you will be presented with a small form to fill in:

![](resources/Configuration/section_icon_example1.png)

Upon submission, the settings page will close and reopen, if all went well the new icon will appear as a selectable option in all Icon fields within the settings page.

![](resources/Configuration/section_icon_example2.png)


