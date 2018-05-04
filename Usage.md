## Setting Up

These steps are necessary for the library to work. Luckily, you don't need to do much more than copy-paste some code into your Script Pane configuration!

### Define the `tooltipCanvas`

The library needs a canvas to draw the tooltips on. This canvas should cover the entire pane (not just the body, but the header and footer as well).

* Add the below widget to your `gui` and change the `rect` to match the dimensions of your interface:

```json
"tooltipCanvas": {
  "type": "canvas",
  "rect": [0, 0, 383, 242],
  "captureMouseEvents": false,
  "mouseTransparent": true,
  "zlevel": 99
}
```

### Define the `tooltipLabel`

The library needs a label to calculate the size of the tooltip.

* Add the below widget to your pane `gui`:

```json
"tooltipLabel": {
  "type": "label",
  "hAnchor": "mid",
  "vAnchor": "mid",
  "visible": false
}
```

## Creating Tooltips

For any widget you want a tooltip, define a `tooltip` object under the widget data.

If you're trying to add a tooltip to a widget that already has data, you may need to adjust your code.

```json5
{
  "type": "button",
  // ...
  "data": {
    "tooltip": {}
  }
}
```

Now, there's various options for your tooltip.

#### • `text`

Sets the tooltip text. This will show up when you hover over the widget. For multiple lines, add line breaks manually.  

```json
"text": "My\nTooltip"
```

#### • `callback`

Alternative to `text`. Set this to a function name and this function will be called. The function should return the text to show.  
**Currently only supports global functions!**

```json
"callback": "myFunc"
```

```lua
local toggle = false
function myFunc()
  return toggle and "active" or "inactive"
end
```

#### • `margin`

Default: `2`  

Distance between the widget and the tooltip.  
Note that the arrow pointing towards the widget extends 2 pixels, meaning it will touch the widget with a value of `2`.

![](https://i.imgur.com/sp6f4PI.png)


#### • `padding`

Default: `2`

Additional space added to the tooltip (surrounding the text).

#### • `border`

Default: `#007F0E`

The border color.

#### • `borderWidth`

Default: `1`

The width of the border.

#### • `background`

Default: `#1E1E1E`

The background color.

#### • `direction`

Default: `top`

Position of the tooltip relative to the widget.  
Any of: `top`, `bottom`, `left` or `right`.
