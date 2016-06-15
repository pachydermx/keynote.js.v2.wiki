# Creating basic elements
After loading jQuery and keynote.js, please create meta and manager objects.

```javascript
var meta = new meta();
var manager = new manager();
```

# Creating objects and states

```javascript
var obj1 = new object(**DOM ID**);
obj1.newStates({...});
```

# Creating pages

# Creating inspector (for debug)
```javascript
var inspector = new inspector(manager);
```

# Assigning jQuery resize (optional)
```javascript
$(window).resize(function(){
meta.update();
manager.refresh();
});
```

# Assigning jQuery load event
```javascript
$(window).load(function(){
// initializing inspector (optional)
inspector.enable("body");
// customized object initializing
obj1.init_with_image("body", **filename**);
// automatic initializing
manager.autoInitObjects();
// initializing sliders (optional)
slider.init();
// go to first page
manager.goto_page(0);
});
```