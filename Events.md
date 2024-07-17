# Universal Events

Universal events apply to both Global and Object scripts. Should multiple scripts use the same event, it is suspected that these events are called in object load order, starting with Global.

## onLoad(...)

> `string` **script_state**: The object's loaded state. This is taken from the script owner's `.script_state` var.

Called by TTS whenever the owning object loads.

```Lua
function onLoad(script_state)

end
```

## onObjectSpawn(...)

Called by TTS whenever an object has finished loading.

> `Object` **obj**: A reference to the object that has finished loading.

```Lua
function onObjectSpawn(obj)
    log(object)
end
```