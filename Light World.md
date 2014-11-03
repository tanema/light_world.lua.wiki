### LightWorld(options)

```lua
local LightWorld = require 'lib' --the directory you've placed the files in (in this repo it's "lib")
local lightWorld = LightWorld({
 -- options here
})
```

Available Options
* ambient - **required** the color of the darkness
* drawBackground - **required** callback for drawing the background
* drawForeground - **required** callback for drawing the forground objects
* refractionStrength - how strong the world refraction is
* reflectionStrength - how string reflection is
* reflectionVisibility - how visible the reflections are
* blur - the amount the shadows are blurred (this makes them seem a bit more natural)
* glowBlur - the amount that glowing object lights are blurred

_The reason the callbacks are used for the foreground and background is that the background needs to be drawn first, then the shadows overtop of it then the foreground then the light effects on the foreground objects. Using callbacks like this makes so that the developer does not have to call many methods for unknown reasons._

### :refreshScreenSize(width, height)
_defaults: (love.graphics.getWidth(), love.graphics.getHeight())_

used for refreshing canvas sizes, this will cascade over the lights and bodies and is very costly so only call this when the screen has been resized.

### :draw(x_offset, y_offset, scale) 
_defaults: (0,0,1)_

The main draw method to be called in love.draw()

### :newLight(x, y, red, green, blue, range)
_**returns** Light_

Creates a new light at position (x, y) with color (red, green, blue) with a shine radius of (range)

### :clearLights()
Clears all lights from the world

### :clearBodies()
Clears all shadow bodies from the world

### :clear()
Clears all shadows and bodies from the world

### :setBackgroundMethod(fn)
_defaults: (empty function)_

Sets the callback for drawing the background

### :setForegroundMethod(fn)
_defaults: (empty function)_

Sets the callback for drawing the foreground

### :setAmbientColor(red, green, blue)
### :setBlur(blur)
### :setShadowBlur(blur)
### :setGlowStrength(strength)
### :setRefractionStrength(strength)
### :setReflectionStrength(strength)
### :setReflectionVisibility(visibility)

### :newRectangle(x, y, w, h)
_**returns** Body_

new rectangle shadowbody with centre at x,y with dimensions w,h

### :newCircle(x, y, r)
_**returns** Body_

new circle shadowbody with the centre at x,y and a radius of r

### :newPolygon(x1, y1, x2, y2, x3, y3, ...)
_**returns** Body_

new shadowbody polygon with the points provided (3 < n < 9)

### :newImage(image, x, y, width, height, ox, oy)
_defaults: width=image_width, height=image_height, ox=0, oy=0_

_**returns** Body_

new shadowbody from an image at point x,y with size of width,height and an offset point of ox,oy

### :newRefraction(normal_map, x, y, width, height)
_**returns** Body_

new refraction shadow body at point x,y with the size of width,height

### :newRefractionHeightMap(height_map, x, y, strength)
_**returns** Body_

new refraction made from a height map that has been converted into a normal map

### :newReflection(normal_map, x, y, width, height)
_**returns** Body_

new reflection shadow body at point x,y with the size of width,height

### :newReflectionHeightMap(height_map, x, y, strength)
_**returns** Body_

new reflection made from a height map that has been converted into a normal map


### :getBodyCount()
_**returns** number_

get number of bodies

### :getBody(n)
_**returns** Body_

get body number n

### :getLightCount()
_**returns** number_
get number of lights

### :getLight(n)
_**returns** Light_

Get light number n

### :remove(Body|Light)
_***returns*** bool true if succeeded false if not_

remove the item from the light world, you can pass in either a light or a shadow body.
