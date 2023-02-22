This section consists of technical details about the special libraries in the software.
# Visualized Extended UI Handler
This is based on Visualized's UI system. The original uiHandler only featured support for basic text, buttons, and drawing rectangles. Obviously, there are more things than that, so some work went into adding more of what's needed. Below is all documentation relating to all classes old and new.
## Text
Simply draws text
### Usage
`uiHandler.drawText(screen, x, y, font, text, rgb="#000000", aa=False)`
Make sure to place it into your game loop so it doesn't appear for one frame while your game loads and disappears
### Possible arguments
|Argument name|Usage|
|-------------|-----|
|`screen`|Pygame screen object, usually called when the game is starting|
|`x`|X position of text, from the center|
|`y`|Y position of text, from the center|
|`font`|Font choice, define this with `yourFontName = pygame.font.Font("pathToFont/font.ttf",size)`|
|`rgb`|Color of the rendered text, in hexadecimal. By default, the text is in black (`#000000`).|
|`aa`|Enable antialiasing. By default it is off, as in its original context, there is no need for crisp, hi-res text|
## Filled rects
Simply draws a rect. Does not work perfectly (in terms of it errors out in some contexts, but used internally).
### Usage
`uiHandler.drawRect(screen, rx, ry,px,py, rgb="#000000", transparent=False, alpha=100)`
### Possible arguments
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
## Buttons
This creates a very customizable button. This is also the start of using classes to define and handle things.
### Usage
#### Initialization


    buttonNameHere = uiHandler.Button(self, font, rx=150, ry=100, px=0, py=0, outline_width=6, image_outline=False, aa=False,
                     button_type="procedural", selected_box_color="#196985", selected_text_color="#b2b2b2",
                     hover_box_color="#2596be", hover_text_color="#ffffff", box_color="#ffffff", text_color="#2596be",
                     outline_color="#000000", text="button", selected_button_image=None, hover_button_image=None,
                     button_image=None, hover_sound=None, click_sound=None, active=True, click_type="left")


A reminder that only two of these 25 arguments are technically required, however, all are useful in some way (check the very exhaustive table below for more uses). This line of code must be run outside your game loop 
#### Update
Because this is designed for pygame, you do have to have an update in your main game loop. Also note, during the while loop, you can update every aspect of the button within the game loop, with some even having custom functions. This function automates two other functions to both draw and update. It also directly supports the `active` argument.


    
     while 1:
         buttonNameHere.update(screen, cursor, events)

#### Moving and resizing the button
This is a new function added to make it easier to move things around, and this isn't the first time you will see it (VERY important when working with windows)

`buttonNameHere.updatePos(self,x,y,w,h)`
### Possible arguments
#### Initialization
#### Updating
#### Moving



