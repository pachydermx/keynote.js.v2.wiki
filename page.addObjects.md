# Usage
page.addObjects(List) adds multiple objects at once.

# Parameter
List is an array of dictionaries or arrays. Each of the dictionary or the array must contain
* **object** the object
* **state** the state index of the object
* **interval** delay
* **duration** animation duration

# Example
```javascript
home.addObjects([{
"object": obj1,
"state": 1,
"interval": 500,
"duration": 1000
}, [obj2, 1, 500, 1000]
};
```