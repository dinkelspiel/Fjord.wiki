Namespace: **Fjord.Modules.Graphics**

class: **texture**
## Texture
##### NOTE: Any method that returns the texture class returns itself for method chaining!

### **Set_Texture**  
#### Function
```cs  
void set_texture(string path) 
```  
#### Example
```cs
texture.set_texture("Player.png")
```  

This example will set the texture for the texture class to a 'Player.png' image in the assets/images folder.

### **Set_Texture**  
#### Function
```cs  
texture set_texture(IntPtr tex)
```  
#### Example
```cs
texture.set_texture(player_intptr_texture)
```  

This example will set the texture for the texture class to a already
existing sdl2 intptr texture.

### **Get_Texture**  
#### Function
```cs  
IntPtr get_texture()
```  
#### Example
```cs
IntPtr intptr_texture = texture.get_texture()
```  

This example will return the sdl2 intptr texture from the texture
class.

### **Set_Origin**
#### Function
```cs
texture set_origin(V2 origin)
```

#### Example
```cs
texture.set_origin(new V2(0, 0))
```

This example sets the origin of the texture to the top left of the 
texture.

### **Set_Origin**
#### Function
```cs
texture set_origin(draw_origin set_origin)
```

#### Example
```cs
texture.set_origin(draw_origin.TOP_LEFT)
```

This example sets the origin of the texture to the top left using 
the draw_origin enumerator. This overload is prefered to using the 
V2 as it updates with the texture scaling.

### **Get_Origin**
#### Function
```cs
V2 get_origin()
```

#### Example
```cs
V2 texture_origin = texture.get_origin()
```

This example returns the origin of the texture.

### **Set_Scale**
#### Function
```cs
texture set_scale(V2f scale)
```

#### Example
```cs
texture.set_scale(new V2f(2, 2))
```

This example sets the scale of the texture to 2x of it's original size.

### **Get_Scale**
#### Function
```cs
V2f get_scale()
```

#### Example
```cs
V2f texture_scale = texture.get_scale()
```

This example returns the scale of the texture.

### **Set_Fliptype**
#### Function
```cs
texture set_fliptype(flip_type flip)
```

#### Example
```cs
texture.set_fliptype(flip_type.horizontal)
```

This example flips the texture horizontally when drawn.

### **Get_Fliptype**
#### Function
```cs
flip_type get_fliptype()
```

#### Example
```cs
flip_type texture_fliptype = texture.get_fliptype()
```

This example returns the fliptype of the texture.

