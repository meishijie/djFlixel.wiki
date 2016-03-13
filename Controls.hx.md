## Controls Static Class

You can access this from everywhere in your codebase
with the static class `Controls`

### Features

* Unified controls for Keyboard and Gamepads. Single function call, checks all inputs.
* Directions check Analog + DPAD + Arrows + Wasd, all at once
* Cursor like input behavior for menus and such.

This helper class is using the 360 controller layout as the master template for checking the controls in the game.
Meaning that in the gamecode, __regardless if a controller is present or not__ you will need to check by __Gamepad ID's__
And those ID's are auto-translated to keyboard keys as well.

### How to use

```
// Check if a button is pressed by calling either:
    Controls.pressed( ID );
    Controls.justPressed( ID );
    Controls.justReleased( ID );
```

The ID of the button to check is one of:
* Controls.X
* Controls.Y
* Controls.A
* Controls.B
* Controls.START
* Controls.SELECT
* Controls.LB
* Controls.RB
* Controls.UP, DOWN, LEFT, RIGHT

#### Keyboard Controls

The default keyboard controls are:
* __[J] [K] [L] [I]__ for the A,B,X,Y face buttons
* __[WASD] or [ARROWS]__ for the direction
* __[SHIFT] [CONTROL]__ for the LB, RB
* __[SPACE] [ENTER]__ for Select and Start

_Example:_

The following code:

```
Controls.pressed ( Controls.A ); 
```

Will check the gamepad __[A]__ button, it will also check the associated aeyboard key for that button, which is the __[K]__ keyboard button.
