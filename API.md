This section consists of technical details about the special libraries in the software.
# Visualized Extended UI Handler
This is based on Visualized's UI system. The original uiHandler only featured support for basic text, buttons, and drawing rectangles. Obviously, there are more things than that, so some work went into adding more of what's needed. Below is all documentation relating to all classes old and new.
## Text
Usage:
`uiHandler.drawText(screen, x, y, font, text, rgb="#000000", aa=False)`
Simply draws
Possible arguments:
|Argument name|Usage|
|-------------|-----|
|`screen`|Pygame screen object, usually called when the game is starting|
