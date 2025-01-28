Foxpat allows you to pat other players by holding crouch and right clicking.

# Events
Uses Figura's EventsAPI. As such, events can be registered the same way you register built-in events. For more information on events, check out the [Figura Wiki](https://figura-wiki.pages.dev/globals/Events/Event)

> [!NOTE]
> FOXAPI custom events are not global. You need to require the api to use these events.

## `ENTITY_PAT()`
This event runs when you get patted or unpatted. The state is the status of the pat event. `0` is for when you're first patted, `1` is when you stop being patted, and `2` is for the duration of you being patted.

**Callback:**

| Name | Type | Description |
| - | - | - |
| patter | Player | The player that is patting you |
| state | number | The current patting state |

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
This event runs when one of your skulls gets patted or unpatted. The state is the status of the pat event. `0` is for when you're first patted, `1` is when you stop being patted, and `2` is for the duration of you being patted.

**Callback:**

| Name | Type | Description |
| - | - | - |
| patter | Player | The player patting your skull |
| state | number | The current patting state |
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

---

## `PATTING()`
This event runs when you pat another player, entity, or block. It can be used as an alternative to summoning particles.

**Callback:**

| Name | Type | Description |
| - | - | - |
| entity | Entity? | Data of the entity you are patting if you're patting an entity |
| block | BlockState? | Data of the block you are patting if you're patting a block |
| boundingBox | Vector3 | The bounding box of the entity or block you're patting |
| allowHearts | boolean | If you're patting a player and that player doesn't allow hearts, this will become false |

**Returns:**

Can either be a table or a single boolean. Returning a single boolean is like returning the same thing in both table entries.

| Type | Description |
| - | - |
| swing | Return true here to cancel **YOUR** swinging or patting animation |
| particles | Return true here to cancel **YOUR** patting particles |

**Example:**

```lua
function events.patting(entity, block, boundingBox, allowHearts)
  print("You are patting something")
end
```