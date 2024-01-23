# C functions
| Function                                              | Description                                             |
| ----------------------------------------------------- | ------------------------------------------------------- |
|**registerHook**(struct hookPool, struct hook)             |Registers the hook to the hook pool                      |
|**addHook**(struct hook, char name, void function, int ref)|Adds a stack to a hook's memory                          |
|**runHook**(struct hook, lua_State)                        |Runs the hook's memory stack                             |
|**freeHook**(struct hook, lua_state)                       |Frees hook's memory from the system                      |
|**createCallback**(size_t, enum dataType)                  |Creates callback for a hook to give to the lua/C function|
|**getCallback**(struct callbacks)                          |Gets the callback in the hook's memory                   |
|**setCallback**(struct callbacks, void data)               |Sets the hook's callbacks                                |

# LUA functions
| Function                                    | Description                                                                        |
| ------------------------------------------- | ---------------------------------------------------------------------------------- |
|**hooks.add**(string hook, string name, function)|Adds a lua function to the hook's memory, callbacks are given depending on hook type|
|**hooks.run**()                                  |Runs all hooks' memory                                                              |
|**hooks.remove**                                 |                                                                                    |
|**hooks.remote**                                 |                                                                                    |

# Hooks managed by inputs.c
| Name | Description                | Callbacks |
| :--: | -------------------------- | --------- |
|Think |Runs each time hooks are ran|           |