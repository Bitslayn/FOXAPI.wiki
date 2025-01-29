FOXAPI has a few functions which are used by the modules. 

# Events
Uses Figura's EventsAPI. As such, events can be registered the same way you register built-in events. For more information on events, check out the [Figura Wiki](https://figura-wiki.pages.dev/globals/Events/Event)

> [!NOTE]
> FOXAPI custom events are not global. You need to require the api to use these events.

## `new()`
Registers a custom event that can be called like a normal event. The super simple method.

**Parameters:**

| Name | Type | Description |
| - | - | - |
| eventName | string | What to call your event |

```lua
events:new("my_event")

function events.my_event() -- Must be all lowercase or all capital
  print("My event ran")
end
```

---

## `newRaw()`
Registers a custom event that can be called like a normal event. The passed table must have a `register` function

This is a really advanced method and if you're ever needing to use this, you already know the basics of how events work. If you need an example of this, you can look at how the [preRender module](https://github.com/Bitslayn/FOXAPI/blob/7cc6c3bc5eb666f068aa0141a4d450f2da9bdad1/FOXAPI/modules/preRender.lua) was made.

**Parameters:**

| Name | Type | Description |
| - | - | - |
| eventName | string | What to call your event |
| event | table | The event table |

```lua
events:newRaw("my_event", {
  register = function(_, func, name)

  end,
  remove = function(_, callback)

  end,
  clear = function()

  end,
  getRegisteredCount = function(_, name)

  end,
})

function events.my_event() -- Must be all lowercase or all capital
  print("My event ran")
end
```