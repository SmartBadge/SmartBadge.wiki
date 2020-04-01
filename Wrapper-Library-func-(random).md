# Widgets  
`import widgets.py`  

## Button widget  
`Button(parent, x, y, width=None, height=None)`  

* _parent_ - Screen object
* _x_           - x co-ordinates relative to top left  
* _y_           - y co-ordinates relative to top right  
* width         - defaults to nothing **FIXME**  
* height        - defaults to nothing **FIXME**

`button.set_text(text)`  
_Updates button text_ 

`button.click()`  
_generates click animation_  

## Line
`Line(parent, x, y, align=)`    
* _x_           - x co-ordinates relative to top left    
* _y_           - y co-ordinates relative to top right     
* _align_       - defaults to lv.ALIGN_CENTER    

`create_style(colour  width, rounded)`  
* _colour_      - defaults to (0x00, 0x3b, 0x75) _deep blue_,     
* _width_       - sets line width (defauts to 3)     
* _rounded_     - sets curves for turns in line (defaults to 1)    

`set_style*(style)`  
* _style_       - style value from create_style,  

`set_points(points)`  
* _points_ - all the points for line to be drawn from  

_format_  -   
[   
              {"x":5, "y":5},     
              {"x":70, "y":70},  
            ]    
