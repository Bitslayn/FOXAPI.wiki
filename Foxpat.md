Foxpat allows you to pat other players by holding crouch and right clicking.

# Events
Uses Figura's EventsAPI. As such, events can be registered the same way you register built-in events.

## `ENTITY_PAT()`
This event runs when you get patted or unpatted.

**Callback:**

| Name | Type | Description |
| - | - | - |
| patter | Player | The player that is patting you |
| state | Event.Pat.state | The current patting state |

**Returns:**

Can either be a table or a single boolean. Returning a single boolean is like returning the same thing in both table entries.

| Type | Description |
| - | - |
| swing | Return true here to cancel swinging or patting animation |
| particles | Return true here to cancel patting particles |

**Example:**

```lua
-- Pat example
function events.entity_pat(patter, state)
  if state ~= 1 then -- State not 1
    print("Being patted by " .. patter:getName())
  end
end

-- Unpat example
function events.entity_pat(patter, state)
  if state == 1 then -- State is 1
    print("Stopped being patted by " .. patter:getName())
  end
end
```

---

## `SKULL_PAT()`
This event runs when one of your skulls gets patted or unpatted.

**Callback:**

| Name | Type | Description |
| - | - | - |
| patter | Player | The player patting your skull |
| state | Event.Pat.state | The current patting state |
| coordinates | Vector3 | This skull's coordinates |

**Returns:**

Can either be a table or a single boolean. Returning a single boolean is like returning the same thing in both table entries.

| Type | Description |
| - | - |
| swing | Return true here to cancel swinging or patting animation |
| particles | Return true here to cancel patting particles |

**Example:**

```lua
-- Pat example
function events.skull_pat(patter, state, coordinates)
  if state ~= 1 then -- State not 1
    print("Your skull at " .. tostring(coordinates) .. " is being patted by " .. patter:getName())
  end
end

-- Unpat example
function events.skull_pat(patter, state, coordinates)
  if state == 1 then -- State is 1
    print("Your skull at " .. tostring(coordinates) .. " stopped being patted by " .. patter:getName())
  end
end
```