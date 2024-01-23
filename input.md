# C functions
| Function      | Description                                             |
| :-----------: | ------------------------------------------------------- |
|**getKey**(int key)|Gets key state                                           |

# LUA functions
| Function      | Description                                             |
| :-----------: | ------------------------------------------------------- |
|**getKey**(int key)|Gets key state                                           |

# Hooks managed by inputs.c
| Name        | Description                    | Callbacks |
| :---------: | ------------------------------ | --------- |
|inputPressed |Runs each time a key is pressed |int key    |
|inputReleased|Runs each time a key is released|int key    |