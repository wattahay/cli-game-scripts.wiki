## -f
> e.g. `python3 beast.py -f`

This option makes the game fit to the terminal. There is a small border.

Making the terminal bigger after starting the game works, and the 'r' key can be pressed to even out the borders after a resize.

However, making the terminal smaller than the board never works.

There is a minimum size of 40 width by 20 height.

For now this option means that the intro screen is transparent because of a regression bug, although it does not look bad.

## -f:x

> e.g. `python3 beast.py -f:4`

Adding a number to the -f option creates more padding around a fitted board, but makes a smaller game size. Once again, the terminal can easily be increased in size either way. Pressing the 'r' key in-game will center the spacing.

Sometimes, with varying terminals the spacing behaves differently. This option can help with some terminals that might have flickering issues when the default spacing is not big enough to fit the board.

## -w:xx

> e.g. `python3 beast.py -f:4 -w:50`

This specifies a custom board width. 

If this is used at the same time as a -f option, then the custom width will take precedent over the -f width, regardless of the -f:x's width padding. However, an unspecified height means that the fitted padding applies for the height.

The same is true for the -h option.

## -h:xx

> e.g. `python3 beast.py -f:4 -w:50`
> e.g. `python3 beast.py -h:28 -w:50`

Same as the -w option, but for height.
