# Introduction

In this section, you will find details on all Events/Classes/functions specific to Tabletop Simulator's Lua scripting. For more general information on how the scripting language of Lua works and what it does on its own, you can review the [Official Lua Documentation](https://www.lua.org/docs.html).

# Tabletop Simulator Terminology

## Object

An in-game physical Object that currently exists in the scene. If an Object is placed inside of a container (Bag/Deck/Infinite Bag) the Object is destroyed and its data is stored with the container's data. Taking an "object" from a container spawns a new Object using the stored data..

## Container

Some Objects are also Containers. These are Bags, Decks and Infinite Bags. These Objects can hold other object's data inside of them much like a container would hold items in real life. **Object data inside of a container is not an Object, and cannot be interacted with as such.** There are specific methods for interacting with Containers.

## Player

A person in the game. Each Player is assigned a Player Color `string` with spectators being "Grey".

## Global Script

Each game/save has a Global script, which is not owned by any Object.

There is only one Global script. It is always present and is always executed before any Object scripts.

Global can be referenced with the key word `Global` from any script.

## Object Scripts

Every in-game Object may also have a script attached to it.

By default, newly created Objects do not have a script attached. However, you can choose to create/edit an Object's script from the Object's context menu (typically opened by right-clicking on the Object).

An Object's script can reference the Object that owns it with the key word `self`. There are many other methods of obtaining Object references.

## GUID

In Tabletop Simulator, a GUID is a unique `string` which can be used to identify in-game Objects. GUIDs are automatically assigned when objects exist within the scene. Automatically created GUIDs are always a 6-character hexidecimal-like `string`.

When an Object spawns, if the spawning Object has a GUID (e.g. from being cloned or saved data), then the new Object will be given a new GUID before it spawns. As objects in containers (bags/decks/etc) are data and not Objects, they do not automatically get new GUIDs assigned to them in this way - only once their contents are moved out into the world.

**Custom Deck Card GUIDs**

>When you first create a custom deck, all cards within the deck share the same GUID. If you need to reference individual GUIDs of cards, then the way to solve this is to lay out all cards from the deck at the same time to allow new GUIDs to be assigned by the game. [This tool](http://steamcommunity.com/sharedfiles/filedetails/?id=1180142950) can be used to simplify the process.

##Deprecated APIs

Throughout this documentation you may come across Lua APIs that are labelled as ``deprecated``. It is advised that you no longer use deprecated APIs. Typically, this is because newer/improved APIs have been introduced that better serve the same purpose.

**Deprecated APIs will not be removed or stop working.**

Existing mods may continue to use deprecated functionality without issue. It is however strongly recommended, that for the best experience you avoid use of deprecated APIs in new code.