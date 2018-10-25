# How to

1) Add a Script node
2) Type something in the includes field
3) Click the folder icon and locate the NodeUtils_XXX.js file
4) Open the Script node
5) Either globally or in a function, add the following:<br/>
`var NU = new NodeUtils()`

This will create an instance of the NodeUtils object, if you don't need it any more just set the variable you created to null, i.e; NU = null. This is generally a good idea once you have used all the node utils functions you need, say, if you want to get a list of all the nodes in the scene you may do something like this:

`var NU = new NodeUtils();`<br />
`var allNodes = NU.GetAllNodes();`<br />
`NU = null;`

This will get all the nodes in the scene, add them to a new array (allNodes) and then remove the Node Utils object from memory, while preserving your new list of nodes in the allNodes variable.

