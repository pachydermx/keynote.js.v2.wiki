# Usage
newState(matrix) creates a new state with all kind of actions.

## Parameters
matrix is a dictionary which contains properties of a state.

There must be position and alpha properties in the matrix.

To set a position, you can rather use an absolute value by creating an array or use an anchor. You can also combine these two methods by adding a shift property which includes the offset array and position with an anchor.

You can add optional details which are mentioned in object.states.

# Example
`
newState({
"position": "center",
"alpha": 1,
"size": [80, 0, 80, 0]
});
`