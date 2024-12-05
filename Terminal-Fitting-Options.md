#### -f

This option makes the game fit to the terminal. There is a small border.

Making the terminal bigger after starting the game works, and the 'r' key can be pressed to even out the borders after a resize.

However, making the terminal smaller than the board never works.

There is a minimum size of 40 width by 20 height.

For now this option means that the intro screen is transparent because of a regression bug, although it does not look bad.

#### -f:x

Adding a number to the -f option creates more padding around the board, but makes a smaller game size. Once again, the terminal can easily be increased in size anyway. Pressing the 'r' key in-game will even out the spacing.

#### -w:xx

This specifies a custom board width. 

If this is used at the same time as a -f option, then the custom width will take precedent over the -f width, regardless of the -f:x's width padding. However, an unspecified height means that the fitted padding applies for the height.

The same is true for the -h option.

#### -h:xx

Same as the -w option, but for height.
