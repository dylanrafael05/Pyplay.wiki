## Documentation
PyPlay is an educational library for children to learn python through a workflow intended to be similar to Scratch. The library wraps Pygame, implementing many of the features in Scratch in Pygame.

PyPlay uses python decorators to mark functions as events, allowing for simple event handling. This exposes the user only to the functions they write, and each function is run independently behind the scenes whenever their relevant event fires.

Sprites are treated as objects, that can be stored in variables using
```py
my_sprite = Sprite('image.png') # creates a sprite with one costume
my_sprite_many = Sprite('image.png', 'image2.png') # creates a sprite with multiple costumes
my_text = Text() # creates an empty text
```
Sounds can also be created using a similar syntax.
```py
my_sound = Sound('sound.ogg')
```

Functions that the user writes run in the context of a specified Sprite. This simplifies calling functions, allowing the user to directly call any provided function without needing to provide the Sprite or call it on the Sprite. Here is an example of a function that runs on startup.

```py
@start(my_sprite)
def sprite_spawn():
    print('Hello, world!')
    wait(2)
    move(100, 100)
    wait(2)
    print("Goodbye, world!")
```

Remember to call `run('your project name')` after all your code is written!

## API
The functions that can be called on sprites are:


`delete(spr: Sprite = None)`
Deletes the sprite provided. If no sprite is provided, deletes itself.


`set_size(factor: int)`
Set the size to a given percentage.


`change_size(factor: int)`
Changes the size by a given percentage.


`move(x: int, y: int)`
Moves a sprite by a given amount on the x and y axis.


`move_to(x: int, y: int)`
Moves a sprite to a given position on the x and y axis.


`move_x(x: int)`
Moves a sprite by a given amount on the x axis (Horizontal)


`move_y(y: int)`
Moves a sprite by a given amount on the y axis (Vertical)


`rotate(angle: int)`
Rotates a sprite by a given angle.


`rotate_to(angle: int)`
Rotates a sprite to a given angle.


`go_to_random_position()`
Moves the sprite to a random position.


`glide_to_position(x: int, y: int, time: int)`
Moves the sprite to a location smoothly over a given amount of time.


`move_forward(distance: int)`
Moves the sprite forward by a given distance.


`move_backward(distance: int)`
Moves the sprite backward by a given distance.


`turn_left(angle: int)`
Rotates the sprite left by a given angle.


`turn_right(angle: int)`
Rotates the sprite right by a given angle.


`is_clone()`
Gets if the sprite is a copy of another sprite.


`clone()`
Creates a clone of this sprite. Clones are duplicates of a sprite which run
`clone_start` events rather than `start` events.


`say(txt: str, time?: float)`
Makes a sprite 'say' something for some amount of time, or forever if no time is provided.


`set_text(txt: ...)`
Makes a `Text` read a new value.
Errors if called on a non-`Text` object.


`change_color(r : int, g: int, b : int)`
Changes the sprite to a given color, where r, g, and b are integers from 0-255.


`ghost(alpha: int)`
Makes the sprite more or less transparent (Higher is more transparent) where alpha is between 0 and 100.


`next_costume()`
Switches the sprite to the next costume.


`play_sound(sound: Sound)`
Plays a sound one time.


`play_sound_forever(sound: Sound)`
Plays a sound on loop, until it is stopped.


`play_until_done(sound: Sound)`
Plays a sound and waits until the sound is done before moving on to the next instruction.


`stop_sound(sound: Sound)`
Stops a sound from playing.


`set_volume(sound: Sound, volume: float)`
Sets the volume of a sound.

## Other functions

`this()`
Gets the current game object, throwing if there is none. `this().my_var` can be used to declare sprite-specific variables!

`maybe_this()`
Gets the current game object, or `None` if there is not one.

`with <object>:`
Changes `this()` to be the given object for the scope of the contained block.

> NOTE: This documentation is incomplete, and some methods may not be documented here!