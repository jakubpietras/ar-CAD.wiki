This page serves mostly as a reference helpful in extending the program with more object types in the future. **Triggers** explain all places in the codebase where a specific action can be started. **Handling** describes the following steps to perform a given action.

# Adding objects
## Top menu bar (`Add`)
1. In **EditorUI**: `RenderMainMenu()` -> `RequestAddObject()` sets a `state.ShouldAddObject` and `state.AddObjectType`
2. In **EditorSceneController**: `ProcessStateChanges()` -> `ProcessAdd()` checks the flag `state.ShouldAddObject` and calls a specific function that creates the object with appropriate components.
3. `state.ClearAddState()` resets the type and the flag.

# Deleting objects


# Updating objects