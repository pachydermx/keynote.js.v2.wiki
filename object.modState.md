# Usage
object.modState(matrix) creates a state mod.

# Parameters
matrix is similar to the matrix used by object.newState(matrix). It is a dictionary with state info. However, in the case of modState, there are two special keys.
* **index** is a key contains the index of the state. For instance, if you want to modify the second state of an object, you need to set **index** to 1
* **mod** is a key contains the mod index. Mods should be defined before you create objects.