
<a href='https://github.com/kennedn/stateful/wiki'>![](resources/Home/banner-2.png)</a>

> **TIP:**  Coming straight from the settings page? Head on over to [Configuration](Configuration) to get started.


# Description

`Stateful` is a Pebble watch app designed to control RESTful API's with minimal clicks. 


![](resources/Home/example1.png)
![](resources/Home/example2.png)
![](resources/Home/example3.png)
![](resources/Home/example4.png)

# Interface

The watch interface is split up into distinct 'tiles'. A tile in `stateful` is a grouping of up to 6 button clicks, each of which can call a RESTful endpoint with arbitrary data.

Each tile has an overflow menu that can be accessed by long pressing the middle button.

Multiple tiles can coexist. There is a menu system which allows navigation between tiles:

![](resources/Home/menuing.gif)

# Navigation

## Menu

<table>
<thead>
<tr>
<th>Example</th>
<th>Button</th>
<th>Type</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="4" style="min-width:144px">
<img src="resources/Home/menuing_menu.gif"></img>
</td>
<td>Up</td>
<td>Short</td>
<td>Move up one tile</td>
</tr>
<tr>
<td>Select</td>
<td>Short</td>
<td>Enter the selected tile</td>
</tr>
<tr>
<td>Down</td>
<td>Short</td>
<td>Move down one tile</td>
</tr>
<tr>
<td>Back</td>
<td>Short</td>
<td>Exit the app</td>
</tr>
</tbody>
</table>

## Tile
<table>
<thead>
<tr>
<th>Example</th>
<th>Button</th>
<th>Type</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="6" style="min-width:144px">
<img src="resources/Home/menuing_tile.gif"></img>
</td>
<td>Up</td>
<td>Short</td>
<td>Trigger up click action</td>
</tr>
<tr>
<td>Select</td>
<td>Short</td>
<td>Trigger middle click action</td>
</tr>
<tr>
<td>Select</td>
<td>Long</td>
<td>Enter or exit the current tiles overflow menu</td>
</tr>
<tr>
<td>Down</td>
<td>Short</td>
<td>Trigger down click action</td>
</tr>
<tr>
<td>Back</td>
<td>Short</td>
<td>Return to tile menu</td>
</tr>
<tr>
<td>Back</td>
<td>Double</td>
<td>Exit the app</td>
</tr>
</tbody>
</table>