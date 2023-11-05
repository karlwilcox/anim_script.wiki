It is possible to group script actions into named “scenes”. Actions within the scene will only be carried out when the scene is started by another action.

To create a new scene add the following to your script, on a new line:

`Scene <name>`

This can be followed by any number of triggers, conditions and a actions that will form part of the scene.

To end a scene, just start a new one, or put on a line on its own:

`Endscene`

(Any actions following the end of the scene will be part of the “top level” set of actions and run automatically).
