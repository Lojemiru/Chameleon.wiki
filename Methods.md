# chameleon_init

Initializes global data structures for Chameleon. Must be called before Chameleon can be used.

**Syntax:**
```gml
chameleon_init();
```
**Returns:** N/A

---

# chameleon_set

Starts Chameleon palette swapping. Call only in a draw event! Must be followed with shader_reset().

**Syntax:**
```gml
chameleon_set(sprite, [index = 0], [mix = 1]);
```
**Returns:** N/A

| Argument | Type | Description |
| :--- | :---| :--- |
| sprite | sprite | The palette sprite to use. |
| [index = 1] | real | Optional. The index of the palette sprite to use. |
| [mix = 1] | real | Optional. The amount (between 0 and 1) that the old and new colors should crossfade. 0 is all old, 1 is all new. |

---

# chameleon_set_surface

Starts Chameleon palette swapping using a surface as the reference table. Call only in a draw event! Must be followed with shader_reset().

**Syntax:**
```gml
chameleon_set_surface(surface, [mix = 1]);
```
**Returns:** N/A

| Argument | Type | Description |
| :--- | :---| :--- |
| sprite | sprite | The palette sprite to use. |
| [mix = 1] | real | Optional. The amount (between 0 and 1) that the old and new colors should crossfade. 0 is all old, 1 is all new. |