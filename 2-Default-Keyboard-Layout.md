# Keyboard Layout

The current default keyboard layout is as follows (defined in `main.py`):

```py
KEY_PATTERN = (
    'up', 'down', '0', '1', '2', '3', '4', '5', '6', '7', '8', '9',
    'q', 'w', 'e', 'r', 't', 'y', 'u', 'p',
    'a', 's', 'd', 'f', 'g', 'h', 'j', 'k', 'l',
    'z', 'x', 'c', 'v', 'b', 'n', 'm',
    'num0', 'num1', 'num2', 'num3', 'num4', 'num5',
    'num6', 'num7', 'num8', 'num9',
    'add', 'subtract', 'multiply', 'divide',
    ',', 'decimal', ';', '\'', '[', ']', '-', '='
)

# Calibration key is required in order to assign the 'Middle C' note
# This value is 0 index based
# In Roblox, make sure that your calibration value is aligned!!!
KEY_CALIBRATION = 28
```
* `left`, `right`, `up`, and `down` represent the `Arrow` keys
* `0` - `9` are the `numeric` keys
* `num0` - `num9`, `add`, `subtract`, `multiply`, `decimal`, and `divide` are keys found on the `Numpad`

----

# Roblox Table

A Roblox table equivalent of the following follows:
```luau
local KC = Enum.KeyCode
        
local KEY_PATTERN: {Enum.KeyCode} = table.freeze {
    KC.Up, KC.Down, 
    KC.Zero, KC.One, KC.Two, KC.Three, KC.Four, 
    KC.Five, KC.Six, KC.Seven, KC.Eight, KC.Nine, 
    KC.Q, KC.W, KC.E, KC.R,
    KC.T, KC.Y, KC.U, KC.P, KC.A,
    KC.S, KC.D, KC.F, KC.G, KC.H,
    KC.J, KC.K, KC.L, KC.Z, KC.X,
    KC.C, KC.V, KC.B, KC.N, KC.M,
    KC.KeypadZero, KC.KeypadOne, KC.KeypadTwo, KC.KeypadThree, KC.KeypadFour, 
    KC.KeypadFive, KC.KeypadSix, KC.KeypadSeven, KC.KeypadEight, KC.KeypadNine,
    KC.KeypadPlus, KC.KeypadMinus, KC.KeypadMultiply, 
    KC.KeypadDivide, KC.Comma, KC.KeypadPeriod, KC.Semicolon, 
    KC.Quote, KC.LeftBracket, KC.RightBracket, 
    KC.Minus, KC.Equals
}

local KEY_CALIBRATION: number = 27
```