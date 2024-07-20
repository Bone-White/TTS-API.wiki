Games frequently need to execute code in response to some action, interaction, or change taking place in the game, collectively referred to as events.

# Event Handlers

Event handlers are **functions you define**, that Tabletop Simulator calls.

There are many event handlers that you can define. Each one gives you an opportunity to handle occurrences of a particular event.

When Tabletop Simulator calls your function, it will provide event-specific details as arguments to your event handler function.

In order for Tabletop Simulator to discover an event handler, it must be defined as a global variable with a specific name. The name that you use depends on which event you wish to handle. Event-specific details are covered below.

**Note**
> Whilst event handler names corresponds with just one type of event. Each event may have multiple corresponding event handlers (i.e. event handler names) that Tabletop Simulator will look for and execute.

There are three types of event handlers:

* [Universal Event Handlers](#universal-event-handlers)
* [Global Event Handlers](#global-event-handlers)
* [Object Event Handlers](#object-event-handlers)

# Event Handler Execution

_Typically_, if there are multiple event handlers for the one event i.e. in an Object script and Global Script and/or multiple Object scripts, then all of these event handlers will be executed.

**Info**
> Some event handlers permit you to return a value in order to trigger an optional side effect. For example, returning false from a "try" event handler will prevent whatever action is being tried. If you return a value that triggers an optional side effect, then subsequent event handlers (for the same event occurrence) will not be executed.

> Should multiple scripts use the same event, it is suspected that these events are called in Object load order, starting with Global.

# Universal Event Handlers

Universal Event Handlers may be defined in the Global script and/or Object scripts.


***
## onBlindfold(...)

Called when a Player puts on or takes off their blindfold.

**onBlindFold(player, blindfolded)**

* `Player` **player**: The Player that has altered their blindfold
* `bool` **blindfolded**: `true` if the Player is putting on their blindfold. `false` if the Player is taking off their blindfold

**Example** 
```Lua
-- Example usage
-- log a message indicating which Player put on or took off their blindfold
function onBlindfold(player, blindfolded)
  if blindfolded then
    log(player.color .. " put their blindfold on.")
  else
    log(player.color .. " took their blindfold off.")
  end
end
```

***
## onChat(...)

Called when a user sends an in-game chat message.

> `return false` to prevent the message appearing in the Game chat window.

**onChat(message, sender)**

* `string` **message**: The message the Player sent via the Game chat window.
* `Player` **sender**: The Player sending the chat message.


```Lua
-- Example usage
-- Prevent the Blue Player from sending messages to other Players. Instead log the message to the host. Permit chat from all other players
function onChat(message, sender)
  if sender.color == "Blue" then
    log("Blue said: " .. message)
    return false
  end

  return true
end
```

***
## onExternalMessage(...)

Called when a custom message is received from an external process via the External Editor API.

**onExternalMessage(data)**

* `table` **data**: The message the Player send via Game chat.

```Lua
-- Example usage
-- log the contents of received custom external messages
function onExternalMessage(data)
  log(data, "External message data")
end
```

***
## onFixedUpdate()

Called every physics tick (90 times a second). This is a frame independent onUpdate().

**Danger**
> Due to the frequency at which this function is called, any implementation must be very simple/fast, in order to avoid slowing down your game.

```Lua
-- Example usage
-- log a message every 180 physics ticks
local tick_count = 0
function onFixedUpdate()
  tick_count = tick_count + 1
  if tick_count >= 180 then
    log("180 physics ticks passed.")
    tick_count = 0
  end
end
```

***
## onLoad(...)

**Global Script**

Called when a saved game (and all Objects it contains) have finished loading. This includes manually loaded games/saves, as well as when a user rewinds.

**Object Script**

This will be called when a saved game finishes loading or when the script-owner Object has finished loading for some other reason e.g. if the script-owner Object was pulled out of a container mid-game.

**onLoad(script_state)**

* `string` **script_state**: The script owner's `.script_state` var. Tthis is an empty string if not otherwise set.

```Lua
-- Example usage
-- Decodes a JSON representation of a game state, consisting of nested tables, strings, numbers and Object GUIDs. Then obtains an Object from the saved GUID.
local some_object -- We'll store an Object reference to use later.
function onLoad(script_state)
  -- JSON decode our saved state
  local state = JSON.decode(script_state)

  -- In this example, we're assuming the existence of some specific saved state data.
  local questions = state.questions -- access a nested table

  for _, qa in ipairs(state.questions) do
    log("Question: " .. qa.question)
    log("Answer: " .. qa.answer)
  end

  some_object = getObjectFromGUID(state.guids.some_object_guid)

  some_object.highlightOn("Blue", 5)
end
```

Refer to onSave(...) to see an example of how this same save state structure could be created. Subscribe to the onSave/onLoad example mod for a more functionally complete example.


***
## onObjectCollisionEnter(...)

Called when an Object starts colliding with a collision registered Object.

**onObjectCollisionEnter(registered_object, collision_info)**

* `Object` **registered_object**: The Object registered to receive collision events.
* `table` **collision_info**: A table containing data about the collision:
  * `Object` **collision_object**: Object coming into contact with `registered_object`.
  * `table` **contact_points**: Table/array full of contact points, where each 3D point is represented by a (number indexed) table, not a Vector.
  * `table` **relative_velocity**: Table (number indexed) representation of a 3D vector (but not a Vector) indicating the direction and magnitude of the collision.

```Lua
-- Example Usage
function onObjectCollisionEnter(registered_object, collision_info)
  log(logString(collision_info.collision_object) .. " collided with " .. logString(registered_object))
end
```

```Lua
-- Example collision_info table
{
  collision_object = objectReference,
  contact_points = {
    {5, 0, -2}
  },
  relative_velocity = {0, 20, 0}
}
```


***
## onObjectCollisionExit(...)

Called when an Object stops colliding with a collision registered Object.

**onObjectCollisionExit(registered_object, collision_info)**

* `Object` **registered_object**: The Object registered to receive collision events.
* `table` **collision_info**: A table containing data about the collision.
  * `Object` **collision_object**: Object leaving contact with `registered_object`.
  * `table` **contact_points**: Table/array full of contact points, where each 3D point is represented by a (number indexed) table, not a Vector.
  * `table` **relative_velocity**: Table (number indexed) representation of a 3D vector (but not a Vector) indicating the velocity of the Object that has moved out of contact.

```Lua
-- Example Usage
function onObjectCollisionExit(registered_object, info)
  log(logString(info.collision_object) .. " stopped colliding with " .. logString(registered_object))
end
```

```Lua
-- Example collision_info table
{
  collision_object = objectReference,
  contact_points = {
    {5, 0, -2}
  },
  relative_velocity = {0, 20, 0}
}
```


***
## onObjectCollisionStay(...)

Called every frame that an Object is colliding with a collision registered Object.

**Warning**
> Due to the frequency at which this function may be called, any implementation must be very simple/fast, in order to avoid slowing down your game.

**onObjectCollisionStay(registered_object, collision_info)**

* `Object` **registered_object**: The Object registered to receive collision events.
* `table` **collision_info**: A table containing data about the collision.
  * `Object` **collision_object**: Object coming into contact with `registered_object`.
  * `table` **contact_points**: Table/array full of contact points, where each 3D point is represented by a (number indexed) table, not a Vector.
  * `table` **relative_velocity**: Table (number indexed) representation of a 3D vector (but not a Vector) indicating the direction and magnitude of the collision.

```Lua
-- Example Usage
function onObjectCollisionStay(registered_object, info)
  log(logString(info.collision_object) .. " still colliding with " .. logString(registered_object))
end
```

```Lua
-- Example collision_info table
{
  collision_object = objectReference,
  contact_points = {
    {5, 0, -2}
  },
  relative_velocity = {0, 20, 0}
}
```


***
## onObjectDestroy(...)

Called the frame after an Object is queued for destruction.

The Object reference (object) is valid in this callback, but won't be valid next frame (as the Object will be destroyed by then).

This event fires immediately before the Object’s onDestroy().

**onObjectDestroy(object)**

* `Object` **object**: The Object that is about to be destroyed.

```Lua
-- Example usage
-- log the name of the Object which is about to be destroyed:
function onObjectDestroy(object)
  log(object.getName())
end
```


***
## onObjectDrop(...)

Called when an Object is dropped by a Player.

**onObjectDrop(player_color, object)**

* `string` **player_color**: Player Color of the Player who dropped the Object.
* `Object` **object**: The Object in game which was dropped.

```Lua
-- Example usage
-- log the player color who dropped an Object, and the logString of that Object
function onObjectDrop(player_color, object)
  log(player_color.. " dropped " .. logString(object))
end
```


***
## onObjectEnterContainer(...)

Called after an Object enters a container.

**onObjectEnterContainer(container, object)**

* `Object` **container**: Container Object that was entered.
* `Object` **object**: Object that entered the container.

```Lua
-- Example usage 
-- After an Object enters a container, log a message showing which Objects interacted:
function onObjectEnterContainer(container, object)
  log("Object " .. tostring(object).. " entered container " .. tostring(container))
end
```


***
## onObjectEnterZone(...)

Called after an Object enters a zone.

_Important_

> Objects with tags will only call this event if the zone they are entering shares at least one tag.

**onObjectEnterZone(zone, object)**

* `Object` **zone**: Zone Object that was entered.
* `Object` **object**: Object that entered the zone.

```Lua
-- Example usage
-- After an Object enters a zone, log a message showing which objects interacted:
function onObjectEnterZone(zone, object)
  log("Object " .. tostring(object) .. " entered Zone " .. tostring(zone))
end
```


***
## onObjectFlick(...)

Called whenever a Player flicks flicks an Object.

**onObjectFlick(object, player_color, impulse)**

* `Object` **object**: The Object that was flicked.
* `string` **player_color**: Player Color of the Player who flicked an Object.
* `Vector` **impulse_vector**: The impulse applied to the Object.

```Lua
-- Example usage
-- log the Player Color, type of the flicked Object, and magnitude of the flick
function onObjectFlick(object, player_color, impulse_vector)
  log(player_color .. " flicked a " .. object.type .. " with impulse " .. impulse_vector:magnitude())
end
```


***
## onObjectHover(...)

Called after the Object being hovered over by a Player's pointer (cursor) changes.

**Tip**
> Objects which have no collider, or Objects whose `.interactable == false` are not ignored for this Event.

**onObjectHover(player_color, object)**

* `string` **player_color**: Player Color of the Player who moved their pointer over an Object.
* `Object` **object**: Object the Player's pointer is hovering over, or `nil` when a Player moves their pointer such that it is no longer hovering over an Object.

**Example** 

```Lua
-- Example usage
-- Each time a Player hovers over an Object, log their Player Color and the Object being hovered over
-- If a Player moves their cursor such that they're no longer hovering over an Object, log "Nothing" instead of the Object
function onObjectHover(player_color, object)
  if object == nil then
    log(player_color .. " hovered over Nothing")
  else
    log(player_color .. " hovered over "..logString(object))
  end
end
```


***
## onObjectLeaveContainer(...)

Called after an Object leaves a container.

onObjectLeaveContainer(container, object)
* `Object` object_container: Container the Object left.
* `Object` object_left: Object that left the container.

**Example** 

```Lua
-- Example usage
-- After an Object leaves a container, log the Object and the Container it left:
function onObjectLeaveContainer(object_container, object_left)
  log("Object " .. logString(object_left) .. " left container " .. logString(object_container))
end
```


***
## onObjectLeaveZone(...)

Called after an Object leaves a zone.

**onObjectLeaveZone(zone, object)**

* `Object` **zone**: Zone that was left.
* `Object` **object**: The Object that left.

```Lua
-- Example usage
-- After an Object leaves a Zone, log the Object and the Zone it left.
function onObjectLeaveZone(zone, object)
  log("Object " .. logString(object) .. " left zone " .. logString(zone))
end
```

***
## onObjectLoopingEffect(...)

Called whenever the looping effect of an AssetBundle is activated.

**onObjectLoopingEffect(object, index)**

* `Object` **object**: AssetBundle which had its loop activated.
* `number` **index**: Index number for the loop activated. The first index is 0.

```Lua
-- Example usage
function onObjectLoopingEffect(object, index)
  log("Loop " .. index .. " activated.")
end
```


***
## onObjectNumberTyped(...)

Called after a Player types a number whilst hovering over an Object, but before any default behaviour would be caused by this interaction (e.g. drawing cards from a deck)

> `return true` to prevent the default behaviour.

**onObjectNumberTyped(object, player_color, number)**

* `Object` **object**: The Object the Player was hovering over whilst typing a number.
* `string` **player_color**: Player Color of the Player that typed the number.
* `number` **number_typed**: The number typed.

**Tip**
> This Event only triggers for objects that have default behaviour when hovering and typing a number (typically containers). You can make this event called by other objects by setting their `.max_typed_number` to a value greater than 0.

```Lua
-- Example usage
-- log the Player Color, the number they entered and the type of Object being hovered over
function onObjectNumberTyped(object, player_color, number_typed)
  log(player_color .. " typed " .. number_typed .. " whilst hovering over a " .. object.type)
end
```

```Lua
-- Example usage
-- Prevent Players drawing more than 2 cards at a time, and send them a message if they attempt to do so
function onObjectNumberTyped(object, player_color, number_typed)
  if object.type == 'Deck' and number_typed > 2 then
    printToColor("You can only draw a maximum of 2 cards.", player_color)
    return true
  end
end
```


***
## onObjectPageChange(...)

Called when an Object's Custom PDF page is changed.

**onObjectPageChange(object)**

* `Object` **object**: The Object whose page was changed.

```Lua
-- Example usage
-- log the name of the Object and which page it changed to
function onObjectPageChange(object)
  log(object.getName() .. " changed page to " .. object.Book.getPage())
end
```


***
## onObjectPeek(...)

Called when a Player peeks at an Object.

**onObjectPeek(object, player)**

* `Object` **object**: The Object that was peeked at.
* `string` **player_color**: Player Color of the Player that peeked.

```Lua
-- Example usage
-- log the color of the Player that peeked at an Object, and the logString of that Object
function onObjectPeek(object, player_color)
  log(player_color .. " peeked at "..logString(object))
end
```


***
## onObjectPickUp(...)

Called after a Player picks up an Object.

**onObjectPickUp(player_color, object)**

* `string` **player_color**: Player Color of the Player who picked up the Object.
* `Object` **object**: Object which was picked up.

```Lua
-- Example usage
-- log the color of the Player that picked up an Object, and the logString of that Object
function onObjectPickUp(player_color, object)
  log(player_color .. " picked up " .. logString(object))
end
```


***
## onObjectRandomize(...)

Called when an Object is randomized. This includes shuffling/shaking/rolling a deck or dice.

**onObjectRandomize(object, player_color)**

* `Object` **object**: The Object which triggered this function.
* `string` **player_color**: Player Color of the Player who triggered the function.

```Lua
-- Example usage
-- log the color of the Player that randomized an Object, and the logString of that Object
function onObjectRandomize(object, player_color)
  log(logString(object).." was randomized by " .. player_color)
end
```

***
## onObjectRotate(...)

Called when a Player rotates an Object.

**Warning**
> Only called in response to explicit rotation actions performed by Players. Will not be called when physics/collisions cause an Object to rotate.

**onObjectRotate(object, spin, flip, player_color, old_spin, old_flip)**

* `Object` **object**: The Object the Player is trying to rotate.
* `number` **spin**: The Object's target spin (around Y-axis) rotation in degrees within the interval [0, 360).
* `number` **flip**: The Object's target flip rotation in degrees within the interval [0, 360).
* `string` **player_color**: Player Color of the Player that performed the rotation.
* `number` **old_spin**: The Object's previous spin (around Y-axis) rotation in degrees within the interval [0, 360).
* `number` **old_flip**: The Object's previous flip rotation in degrees within the interval [0, 360).

```Lua
-- Example usage
-- When an Object is rotated, log which Player Color was responsible and which rotation was performed.
function onObjectRotate(object, spin, flip, player_color, old_spin, old_flip)
 if spin ~= old_spin then
  log(player_color .. " spun " .. logString(object) .. " from " .. old_spin .. " degrees to " .. spin .. " degrees")
 end

 if flip ~= old_flip then
  log(player_color .. " flipped " .. logString(object) .. " from " .. old_flip .. " degrees to " .. flip .. " degrees")
 end
end
```


***
## onObjectSearchEnd(...)

Called when a search is finished on a container.

**onObjectSearchEnd(object, player_color)**

* `Object` **object**: The Object which was searched.
* `string` **player_color**: Player Color of the Player who triggered the function.


***
## onObjectSearchStart(...)

Called when a search is started on a container.

**onObjectSearchStart(object, player_color)**

* `Object` **object**: The Object which was searched.
* `string` **player_color**: Player Color of the Player who triggered the function.


***
## onObjectSpawn(...)

Called when an object is spawned/created.

**onObjectSpawn(object)**

* `Object` **object**: Object which was spawned.

```Lua
function onObjectSpawn(object)
  log(object)
end
```


***
## onObjectStateChange(...)

Called after an Object changes state.

**onObjectStateChange(object, old_state_guid)**

* `Object` **object**: The new Object that spawned as a result of the state change.
* `string` **old_state_guid**: The GUID of previous state/Object.

```Lua
-- Example usage
-- log the current Object's GUID and previous state's GUID.
function onObjectStateChange(object, old_state_guid)
  log("New state GUID: " .. object.guid)
  log("Previous state GUID: " .. old_state_guid)
end
```


***
## onObjectTriggerEffect(...)

Called whenever the trigger effect of an AssetBundle is activated.

**onObjectTriggerEffect(object, index)**

* `Object` **object**: AssetBundle Object which had its trigger activated.
* `number` **index**: Index number for the trigger activated.

```Lua
function onObjectTriggerEffect(object, index)
  log("Loop " .. index .. " activated.")
end
```


***
## onPlayerAction(...)

Called when a Player attempts to perform a Player Action.

> `return false` to prevent the action's default behavior.

**onPlayerAction(player, action, targets)**

* `Player` **player**: Player that is attempting the action.
* `number` **action**: Player Action that is being attempted.
* `table` **targets**: List of objects which are the target of the action being attempted.

### Player Actions

The action parameter will be provided as an equal to a Player.Action.* property e.g. Player.Action.FlipOver.

Please refer to the examples below, for a demonstration of how you can check which action is being attempted.
|Player Action `number`|Player.Action.*|Player is attempting to...|
|---|---|---|
|1|Copy|Copy (or commence cloning) the targets.|
|2|Cut|Cut (copy and delete) the targets.|
|3|Delete|Delete the targets.|
|4|FlipIncrementalLeft|Incrementally rotate the targets counter-clockwise around their flip axes, typically the scene's Z-axis.|
|5|FlipIncrementalRight|Incrementally rotate the targets clockwise around their flip axes, typically the scene's Z-axis.|
|6|FlipOver|Rotate the targets 180 degrees around their flip axes, typically the scene's Z-axis i.e. toggle the targets between face up and face down.|
|7|Group|Group the targets.|
|8|Paste|Paste (spawn) the targets.|
|9|PickUp|Pick up the targets.|
|10|Randomize|Randomize the targets.|
|11|RotateIncrementalLeft|Rotate the targets incrementally, typically counter-clockwise around the scene's Y-axis. Instead of being rotated exclusively around the Y-axis, dice will be rotated to the previous rotation value.|
|12|RotateIncrementalRight|Rotate the targets incrementally, typically clockwise around the scene's Y-axis. Instead of being rotated exclusively around the Y-axis, dice will be rotated to the next rotation value.|
|13|RotateOver|Rotate the targets 180 degrees around the scene's Y-axis.|
|14|Select|Add the targets to the Player's selection.|
|15|Under|Move the targets underneath objects below them on table.|

```Lua
-- Example usage
-- Prevent more than 2 objects being flipped over in the same Action.
function onPlayerAction(player, action, targets)
  if action == Player.Action.FlipOver
  or action == Player.Action.FlipIncrementalLeft
  or action == Player.Action.FlipIncrementalRight
  then
    return #targets <= 2
  end

  return true
end
```

```Lua
-- Example usage
-- Only allow the Black Player (Game Master) to delete Cards and Decks.
function onPlayerAction(player, action, targets)
  if action == Player.Action.Delete and player.color ~= "Black" then
    for _, target in ipairs(targets) do
      if target.type ~= "Card" and target.type ~= "Deck" then
        target.destroy()
      end
    end

    return false
  end

  return true
end
```


***
## onPlayerChangeColor(...)

Called when a Player changes color or selects it for the first time. It also returns "Grey" if they disconnect.

**onPlayerChangeColor(player_color)**

* `string` **player_color**: Player Color of the player who triggered the function.

```Lua
function onPlayerChangeColor(color)
  log(color)
end
```


***
## onPlayerChangeTeam(...)

Called when a Player changes Team.

**onPlayerChangeTeam(player_color, team)**

* `string` **player_color**: Player Color of the Player who triggered the function.
* `string` **team**: Team to which the Player has changed. Options below:
  * "" (empty string, if changed to None)
  * Diamonds
  * Hearts
  * Jokers
  * Clubs
  * Spades

```Lua
function onPlayerChangeTeam(player_color, team)
  log(player_color)
  log(team)
end
```


***
## onPlayerChatTyping(...)

Called when a Player starts or stops typing in the Game chat window.

**onPlayerChatTyping(player, typing)**

* `Player` **player**: The Player who started or stopped typing.
* `bool` **typing**: `true` if they just started typing, `false` if they just stopped.

```Lua
function onPlayerChatTyping(player, typing)
  log(player)
  log(typing)
end
```


***
## onPlayerConnect(...)

Called when a Player connects to a game.

**onPlayerConnect(player)**

* `Player` **player**: Player that connected.


***
## onPlayerDisconnect(...)

Called when a Player disconnects from a game.

**onPlayerDisconnect(player)**

* `Player` **player**: Player that disconnected.


***
## onPlayerPing(...)

Called when a Player pings a location.

**onPlayerPing(player, position)**

* `Player` **player**: Player who performed the ping.
* `Vector` **position**: The location that was pinged.
* `Object` **object**: If the Player pinged on top of an Object, that Object. Otherwise, `nil`

```Lua
-- Example usage
-- When a Player pings a location, log a message with their Player Color and the coordinates pinged.
function onPlayerPing(player, position, object)
  if object then
    log(player.color .. " pinged " .. object.getName() .. " at " .. position:string())
  else
    log(player.color .. " pinged " .. position:string())
  end
end
```


***
## onPlayerTurn(...)

Called at the start of a Player's turn. Turns must be enabled.

**onPlayerTurn(player, previous_player)**

* `Player` **player**: Player whose turn is starting.
* `Player` **previous_player**: Player whose turn just finished, or nil if this is the first turn.

```Lua
-- Example usage
-- When a new turn starts, log whose turn ended and whose turn it now is:
function onPlayerTurn(player, previous_player)
  if previous_player == nil then
    log(player.color .. " is going first. It's now their turn.")
  else
    log(previous_player.color .. "'s turn is over. It's now " .. player.color .. "'s turn.")
  end
end
```


***
## onSave()

Return a `string`.

This event handler provides you with an opportunity to persist your script's state, such that when a save game is loaded (or the user rewinds) the data you've persisted will be made available to onLoad(...).

A script's saved state is just a singular `string`. The convention for storing complex state is to create a Lua table, JSON.encode(...) it, and return the JSON encoded string from this function.

**Global Script**

This event is called whenever the user manually saves game, when an auto-save is created and when a rewind checkpoint is created, by default, that's every 10 seconds. Due to the frequency at which this event handler is called, it's important that your function be fast.

**Object Script**

In addition to saves and rewind checkpoints, this event handler will also be called on an Object that requires its state be saved mid-game e.g. when the script-owner Object enters a container.

**Tip**
> JSON.encode(...) has limitations with regards to what data it can encode. It cannot encode references to Objects. If you wish to encode a reference to an Object, encode the Object's GUID and in onLoad(...) obtain a new Object reference via getObjectFromGUID(...).

**Warning**
> Pressing "Save & Play" (in either the in-game Scripting Editor or Atom) does not trigger the save event.

In this context "Save" is referring to saving your script only. Save & Play will in fact reload your game, discarding any non-scripting changes made since the game was last (manually) loaded/saved.

```Lua
-- Example usage
-- Returns a JSON encoding of a game state consisting of nested tables, strings, numbers and Object references (encoded as GUIDs)
-- In this example, some_object is an Object
function onSave()
  local state = {
    questions = { -- nested table
      {
        question = "What day comes after Saturday?", -- string
        answer = "Sunday",
      },
      {
        question = "Unknown",
        answer = 42, -- number
      }
    },
    guids = {
      some_object = some_object.guid -- GUID (a string)
    }
  }
  return JSON.encode(state)
end
```

Refer to onLoad(...) to see an example of this same save state structure being loaded. Subscribe to the onSave/onLoad example mod for a more functionally complete example.


***
## onScriptingButtonDown(...)

Called when a scripting button (numpad by default) is pressed. The index range that is returned is 1-10.

**onScriptingButtonDown(index, player_color)**

* `number` **index**: Index number, representing which key was pressed.
* `string` **player_color**: Player Color of the Player who triggered the function.

```Lua
function onScriptingButtonDown(index, color)
  log(index)
end
```


***
## onScriptingButtonUp(...)

Called when a scripting button (numpad by default) is released. The index range that is returned is 1-10.

**onScriptingButtonUp(index, player_color)**

* `number` **index**: Index number, representing which key was released.
* `string` **player_color**: Player Color of the Player who triggered the function.

```Lua
function onScriptingButtonUp(index, color)
  log(index)
end
```


***
## onUpdate()

Called every frame.

**Danger**
> Due to the frequency at which this function is called, any implementation must be very simple/fast, in order to avoid slowing down your game.

```Lua
-- Example usage
-- log a message every 180 frames.
local frame_count = 0
function onFixedUpdate()
  frame_count = frame_count + 1
  if frame_count >= 180 then
    log("180 frames passed.")
    frame_count = 0
  end
end
```

# Global Event Handler Details

Global Event Handlers may only be defined in the Global script.

If you define a function using the name of a Global Event Handler in an Object script. It simply won't be called.


***
## onZoneGroupSort(...)

Called when sorting is required for a group of objects being laid out by a layout zone.

Return a table of objects (those provided in group) to override the layout zone's ordering algorithm. Return nil to use the layout zone's default order.

**onZoneGroupSort(zone, group, reversed)**

* `Object` **zone**: Layout zone which is laying out the group of objects.
* `Table` **group**: List of objects that are being grouped together in the layout zone.
* `Object` **reversed**: Whether the layout zone has been configured to sort in reverse.

```Lua
-- Example usage
-- Sort objects by value. Please note that, by default, objects do not have a value. You'd have to assign your objects values first.
function onZoneGroupSort(zone, group, reversed)
 table.sort(group, function(a, b)
  return a.value < b.value
 end)
  return group
end
```


***
## tryObjectEnterContainer(...)

Called when an Object attempts to enter a container.

> `return false` to prevent the Object from entering.

**tryObjectEnterContainer(container, object)**

* `Object` **container**: The container the Object is trying to enter.
* `Object` **object**: The Object entering the container.

```Lua
function tryObjectEnterContainer(container, object)
  log(object.getName()) -- log entering Object's name
  return true -- Allows object to enter.
end
```


***
## tryObjectRandomize(...)

Called when a Player attempts to randomize an Object.

> `return false` to prevent the Object being randomized.

**tryObjectRandomize(object, player_color)**

* `Object` **object**: The Object the Player is trying to randomize.
* `string` **player_color**: Player Color of the Player that is attempting the randomization.

```Lua
-- Example usage
-- Only allow the Blue Player to randomize objects.
function tryObjectRandomize(object, player_color)
  return player_color == "Blue"
end
```


***
## tryObjectRotate(...)

Called when a Player attempts to rotate an Object.

> `return false` to prevent the Object being rotated.

**tryObjectRotate(object, spin, flip, player_color, old_spin, old_flip)**

* `Object` **object**: The Object the Player is trying to rotate.
* `number` **spin**: The Object's target spin (around Y-axis) rotation in degrees within the interval [0, 360].
* `number` **flip**: The Object's target flip rotation in degrees within the interval [0, 360].
* `string` **player_color**: Player Color of the Player that is attempting the rotation.
* `number` **old_spin**: The Object's current spin (around Y-axis) rotation in degrees within the interval [0, 360].
* `number` **old_flip**: The Object's current flip rotation in degrees within the interval [0, 360].

```Lua
-- Example usage
-- Only allow the blue Player to rotate objects.
function tryObjectRotate(object, spin, flip, player_color, old_spin, old_flip)
  return player_color == "Blue"
end
```

# Object Event Handler Details

***
## onCollisionEnter(...)

Called when an Object starts colliding with the script-owner Object.

**onCollisionEnter(collision_info)**

* `table` **collision_info: A table containing data about the collision.
  * `Objct` **collision_object**: Object coming into contact with the script-owner Object.
  * `Table` **contact_points**: Table/array full of contact points, where each 3D point is represented by a (number indexed) table, not a Vector.
  * `Table` **relative_velocity**: Table (number indexed) representation of a 3D vector (but not a Vector) indicating the direction and magnitude of the collision.

```Lua
-- Example Usage
function onCollisionEnter(info)
  log(tostring(info.collision_object) .. " collided with " .. tostring(self))
end
```

```Lua
-- Example collision_info table
{
  collision_object = objectReference,
  contact_points = {
    {5, 0, -2}
  },
  relative_velocity = {0, 20, 0}
}
```


***
## onCollisionExit(...)

Called when an Object stops colliding with the script-owner Object.

**onCollisionExit(collision_info)**

* `table` **collision_info: A table containing data about the collision.
  * `Object` **collision_object**: Object leaving contact with the script-owner Object.
  * `table` **contact_points**: Table/array full of contact points, where each 3D point is represented by a (number indexed) table, not a Vector.
  * `table` **relative_velocity**: Table (number indexed) representation of a 3D vector (but not a Vector) indicating the velocity of the Object that has moved out of contact.

```Lua
-- Example Usage
function onCollisionExit(info)
  log(tostring(info.collision_object) .. " stopped colliding with " .. tostring(self))
end
```

```Lua
-- Example collision_info table
{
  collision_object = objectReference,
  contact_points = {
    {5, 0, -2}
  },
  relative_velocity = {0, 20, 0}
}
```


***
## onCollisionStay(...)

Called every frame that an Object is colliding with the script-owner Object.

**Warning**
> Due to the frequency at which this function may be called, any implementation must be very simple/fast, in order to avoid slowing down your game.

onCollisionStay(collision_info)

* `table` **collision_info**: A table containing data about the collision.
  * `Object` **collision_object**: Object coming into contact with the script-owner Object.
  * `table` **contact_points**: Table/array full of contact points, where each 3D point is represented by a (number indexed) table, not a Vector.
  * `table` **relative_velocity**: Table (number indexed) representation of a 3D vector (but not a Vector) indicating the direction and magnitude of the collision.

```Lua
-- Example Usage
function onCollisionStay(info)
  log(tostring(info.collision_object) .. " still colliding with " .. tostring(self))
end
```

```Lua
-- Example collision_info table
{
  collision_object = objectReference,
  contact_points = {
    {5, 0, -2}
  },
  relative_velocity = {0, 20, 0}
}
```


***
## onDestroy()

Called when the script-owner Object is about to be destroyed.

The self (the script-owner Object) is valid in this callback, but won't be valid next frame (as the Object will be destroyed by then).

This event fires immediately after onObjectDestroy().

```Lua
-- Example usage
-- log a message when the script-owner Object is destroyed.
function onDestroy()
  log("This object was destroyed!")
end
```


***
## onDrop(...)

Called when the script-owner Object is dropped.

**onDrop(player_color)**

* `string` **player_color**: Player Color of the Player.

```Lua
function onDrop(color)
  log(color)
end
```


***
## onFlick(...)

Called when a Player flicks the script-owner Object.

**onFlick(player_color, impulse)**

* `string` **player_color**: Player Color of the Player who flicked the script-owner Object.
* `table` **impulse**: The impulse applied to the script-owner Object.

```Lua
-- Example usage
-- log the Player Color and magnitude of the flick:
function onFlick(player_color, impulse)
  log(player_color .. " flicked with impulse " .. impulse:magnitude())
end
```


***
## onGroupSort(...)

Called when sorting is required for a group of objects being laid out by the script-owner layout zone.

Return a table of objects (those provided in group) to override the layout zone's ordering algorithm. Return nil to use the layout zone's default order.

**onGroupSort(group, reversed)**

* `table` **group**: List of objects that are being grouped together in the layout zone.
* `bool` **reversed**: Whether the layout zone has been configured to sort in reverse.

```Lua
-- Example usage
-- Sort objects by value. Please note that most Objects do not have a value by default. You'd have to assign your Objects' values first.
function onGroupSort(group, reversed)
  table.sort(group, function(a, b)
    return a.value < b.value
  end)
  return group
end
```


***
## onHover(...)

Called when a player moves their pointer (cursor) over the script-owner Object.

**onHover(player_color)**

* `string` **player_color**: Player Color of the Player who moved the pointer over the script-owner Object.

```Lua
function onHover(player_color)
  log(player_color)
end
```


***
## onNumberTyped(...)

Called when a Player types a number while hovering over the script-owner Object.

**onNumberTyped(player_color, number)**

* `string` **player_color**: Player Color of the Player that typed the number.
* `number` **number**: The number typed.

> `return true` to prevent the default behaviour.

**Tip**
> This Event only triggers for objects that have default behaviour when hovering and typing a number (typically containers). You can make this event called by other objects by setting their `.max_typed_number` to a value greater than 0.

```Lua
-- Example usage
-- log the Player Color and the number they typed:
function onNumberTyped(player_color, number)
  log(player_color .. " typed " .. number)
end

```Lua
-- Example usage
-- Prevent Players drawing more than 2 cards at a time (from the script-owner Object):
function onNumberTyped(player_color, number)
  if self.type == "Deck" and number > 2 then
    log("Sorry. You can only draw a maximum of 2 cards.")
    return true
  end
end
```


***
## onPageChange()

Called when the script-owner Custom PDF's page is changed.

```Lua
-- Example usage
-- log the script-owner Object's name and what page it changed to:
function onPageChange()
  log(self.getName() .. " changed page to " .. self.Book.getPage())
end
```


***
## onPeek(...)

Called when a Player peeks at the script-owner Object.

**onPeek(player_color)**

* `string` **player_color**: Player Color of the Player that peeked.

```Lua
-- Example usage
-- log the color of the Player that peeked at the script-owner Object.
function onPeek(player_color)
  log(player_color .. " peeked.")
end
```


***
## onPickUp(...)

Called when a Player picks up the script-owner Object.

**onPickUp(player_color)**

* `string` **player_color**: Player Color of the Player.

```Lua
function onPickUp(color)
  log(color)
end
```


***
## onRandomize(...)

Called when the script-owner Object is randomized. Like when shuffling a deck or shaking dice.

**onRandomize(player_color)**

* `string` **player_color**: Player Color of the Player who triggered the function.

```Lua
function onRandomize(color)
  log(self.getName() .. " was randomized by " .. color)
end
```


***
## onRotate(...)

Called when a Player rotates script-owner Object.

**Warning**
> Only called in response to explicit rotation actions performed by Players. Will not be called when physics/collisions cause the script-owner Object to rotate.

**onRotate(spin, flip, player_color, old_spin, old_flip)**

* `number` **spin**: The script-owner Object's target spin (around Y-axis) rotation in degrees within the interval [0, 360].
* `number` **flip**: The script-owner Object's target flip rotation in degrees within the interval [0, 360].
* `string` **player_color**: Player Color of the player that performed the rotation.
* `number` **old_spin**: The script-owner Object's previous spin (around Y-axis) rotation in degrees within the interval [0, 360].
* `number` **old_flip**: The script-owner Object's previous flip rotation in degrees within the interval [0, 360].

```Lua
-- Example usage
-- When the script-owner Object is rotated, log which Player was responsible and which rotation was performed.
function onRotate(spin, flip, player_color, old_spin, old_flip)
  if spin ~= old_spin then
    log(player_color .. " spun " .. tostring(self) .. " from " .. old_spin .. " degrees to " .. spin .. " degrees")
  end

  if flip ~= old_flip then
    log(player_color .. " flipped " .. tostring(self) .. " from " .. old_flip .. " degrees to " .. flip .. " degrees")
  end
end
```


***
## onSearchEnd(...)

Called when a player first searches the script-owner Object.

**onSearchEnd( player_color)**

* `string` **player_color**: Player Color of the Player.


***
## onSearchStart(...)

Called when a player finishes searching the script-owner Object.

**onSearchStart(player_color)**

* `string` **player_color**: Player Color of the Player.


***
## onStateChange(...)

Called when the script-owner Object spawned as a result of an Object state change.

**onStateChange(old_state_guid)**

* `string` **old_state_guid**: The GUID of previous state/Object.

```Lua
-- Example usage
-- log the current Object's GUID and previous state's GUID.
function onStateChange(old_state_guid)
  log("New state GUID: " .. self.guid)
  log("Previous state GUID: " .. old_state_guid)
end
```


***
## tryObjectEnter(...)

Called when another Object attempts to enter the script-owner Object (container).

> `return false` to prevent the Object from entering.

**tryObjectEnter(object)**

* `Object` **object**: The Object that has tried to enter the script-owner Object.

```Lua
-- Example usage
-- log the name of the Object entering the script-owner container.
function tryObjectEnter(object)
  log(object.getName())
  return true -- Allows the object to enter.
end
```


***
## tryRandomize(...)

Called when a player attempts to randomize the script-owner Object.

> `return false` to prevent the randomization taking place.

**tryRandomize(player_color)**

* `string` **player_color**: Player Color of the player that is attempting the randomization.

```Lua
-- Example usage
-- Only allow the blue player to randomize the script-owner Object.
function tryRandomize(player_color)
  return player_color == "Blue"
end
```


***
## tryRotate(...)

Called when a player attempts to rotate the script-owner Object.

> `return false` to prevent the rotation taking place.

**tryRotate(spin, flip, player_color, old_spin, old_flip)**

* `number` **spin**: The script-owner Object's target spin (around Y-axis) rotation in degrees within the interval [0, 360].
* `number` **flip**: The script-owner Object's target flip rotation in degrees within the interval [0, 360].
* `string` **player_color**: Player Color of the player that is attempting the rotation.
* `number` **old_spin**: The script-owner Object's current spin (around Y-axis) rotation in degrees within the interval [0, 360].
* `number` **old_flip**: The script-owner Object's current flip rotation in degrees within the interval [0, 360].

```Lua
-- Example usage
-- Only allow the Blue Player to rotate the script-owner Object.
function tryRotate(spin, flip, player_color, old_spin, old_flip)
  return player_color == "Blue"
end
```