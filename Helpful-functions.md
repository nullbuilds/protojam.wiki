# Introduction

Have you ever searched the Godot docs looking for a function and thinking "surely there has to be a function to..." only to not find what you're looking for? ProtoJam comes packed with a variety of commonly needed static functions to help fill that gap, including:

* Graceful shutdown
* Framerate independent lerps
* Time formatting
* and more...

# Using CollectionUtils

The `CollectionUtils` class provides supplemental functions for `Dictionary` and `Array`.

## `get_or_create(dictionary, key, callable)`

Performs the same function as `Dictionary.get_or_add(key, default)` but defers to a callable to produce the default value. This is ideal for situations where the default value requires initialization beyond its construction or should not be constructed when not required.

```gdscript
var _npcs: Dictionary[String, NonPlayerCharacter] = {}

func _ready() -> void:
	CollectionUtils.get_or_add(_npcs, "blacksmith", _spawn_blacksmith) # Invokes _spawn_blacksmith and stores the result
	CollectionUtils.get_or_add(_npcs, "blacksmith", _spawn_blacksmith) # Returns the previously created blacksmith


func _spawn_blacksmith() -> NonPlayerCharacter:
	var npc: BlacksmithCharacter= BlacksmithCharacter.new()
	add_child(npc)
	return npc
```

## `filterd(dictionary, filter)`

Returns a copy of a dictionary with only the filtered entries remaining similar to `Array.filter`. Returning `true` from the `filter` callable will retain the key/value pair it was called with.

```gdscript
var items: Dictionary[StringName, int] = {
	&"egg": 2,
	&"bullet": 20,
	&"herb": 0,
	&"key": -1,
}

# Remove egg items
var egg_filter: Callable = func(key: Variant, _value: Variant) -> bool:
	return &"egg" != key


# Prints { "bullet": 20, "herb": 0, "key": -1 }
print(CollectionUtils.filterd(items, egg_filter))
```

## `remove_all(a, b)`

Removes all entries from the first array that are also in the second array.

```gdscript
var a: Array[int] = [1, 2, 3, 4, 5]
var b: Array[int] = [2, 4]

# Prints [ 1, 3, 5 ]
print(CollectionUtils.remove_all(a, b))
```

# Using NodeUtils
 
🚧 WIP

* quit_gracefully
* get_tree
* connect_descendant_signal
* focus_first_available

# Using PhysicsUtils

🚧 WIP

* is_on_floor

# Using RandomUtils

🚧 WIP

* pick_random

# Using TimeUtils

🚧 WIP

* framerate_aware_lerp_weight
* minutes_to_millis
* seconds_to_millis
* minutes_to_centis
* seconds_to_centis
* millis_to_centis
* millis_to_minutes
* millis_to_seconds
* centis_to_minutes
* centis_to_seconds
* format_stopwatch
