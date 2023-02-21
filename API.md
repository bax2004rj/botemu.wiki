This section consists of technical details about the special libraries in the software.
# Visualized Extended UI Handler
This is based on Visualized's UI system. The original uiHandler only featured support for basic text, buttons, and drawing rectangles. Obviously, there are more things than that, so some work went into adding more of what's needed. Below is all documentation relating to all classes old and new.
## Text
Simply draws text
Usage:
`uiHandler.drawText(screen, x, y, font, text, rgb="#000000", aa=False)`
Possible arguments:
|Argument name|Usage|
|-------------|-----|
|`screen`|Pygame screen object, usually called when the game is starting|
|`x`|X position of text, from the center|
|`y`|Y position of text, from the center|
|`font`|Font choice, define this with `yourFontName = pygame.font.Font("pathToFont/font.ttf",size)`|
|`rgb`|Color of the rendered text, in hexadecimal. By default, the text is in black (`#000000`).|
|`aa`|Enable antialiasing. By default it is off, as in its original context, there is no need for crisp, hi-res text|
## Filled rects:
Simply draws a rect. Does not work perfectly (in terms of it errors out in some contexts)
Usage:
`uiHandler.drawRect(screen, rx, ry,px,py, rgb="#000000", transparent=False, alpha=100)`
Possible arguments:
|Argument name|Usage|
|-------------|-----|
|`screen`|Pygame screen object, usually called when the game is starting|
|`rx`|X position of rect, from top left|
|`ry`|Y position of rect, from top left|
|`px`|Width|
|`py`|height|
|`rgb`|Color of the rendered text, in hexadecimal. By default, the rect is in white (`#FFFFFF`).|
|`transparent`|Enable transparency, by default false|
|`alpha`|How transparent the rendered rect is, defaults to 100 (not transparent at all). Transparent must be set to true for this to work|
