Namespace: **Fjord.Modules.Graphics**

## Drawing Primitives
Class: **draw**

Rectangle:
* Rectangle: <br/> 
  `void rect(IntPtr renderer, SDL.SDL_Rect rect, byte r, byte g, byte b, byte a, bool fill, bool relative = false)`<br/>
  Example: <br/>
  `draw.rect(game_manager.renderer, new SDL.SDL_Rect(0, 0, 50, 50), 255, 255, 255, 255, true, false)`<br/>
  This example draws a white rectangle with a width and height of 50 in the far top left that doesn't move with the camera.<br/>

* Round Rectangle: <br/>
  `void round_rect(IntPtr renderer, SDL.SDL_Rect rect, byte r, byte g, byte b, byte a, int border_radius, bool fill)`<br/>
  Example: <br/>
  `draw.round_rect(game_manager.renderer, new SDL.SDL_Rect(0, 0, 50, 50), 255, 255, 255, 255, 10, true, false)`<br/>
  This example draws a white rectangle with a width and height of 50 and border radius of 10 in the far top left that doesn't move with the camera.<br/>
  (Round Rectangle is inefficient and should not be used frequently)

Circle: 
* Circle: <br/> 
  `void circle(IntPtr renderer, int x, int y, int radius, byte r, byte g, byte b, byte a)`<br/>
  Example: <br/>
  `draw.circle(game_manager.renderer, 50, 50, 50, 255, 255, 255, 255)`<br/>
  This example draws a white circle in the top left of the screen with a border radius of 50.<br/>

* Quarter: <br/>
  `void quarter(IntPtr renderer, int x, int y, int radius, byte r, byte g, byte b, byte a, int side)`<br/> 
  Example: <br/>
  `draw.circle(game_manager.renderer, 50, 50, 50, 255, 255, 255, 255, 1)`<br/>
  This example draws a white 1/4 circle with the top left quarter showing at the top left of the window.<br/> 

