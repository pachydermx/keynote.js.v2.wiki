# Usage
object.newStates is a convenient way to create several states at once.

# parameters
this method accepts an array with parameters in object.newState

# Example
`
test.newStates([{
            "position": "center",
            "alpha": 0
        }, {
            "position": "center",
            "shift": [0, 0, 0, 200],
            "alpha": 1,
            "func_complete": function(){
                console.log("hello world");
            }
        }, {
            "position": "center",
            "shift": [0, 0, 0, 100],
            "alpha": 1
        }]);
`