## -f
`python3 beast.py -f`

This option makes the game fit to that present terminal size. There is a small border.

Once the game is started, the board size does not change. In the future this might be a pre-level setting.

The game does not go lower than 40 width by 20 height.

It makes sense to:

1. make the terminal the desired size of the board
2. start the game: `python3 beast.py -f`
3. increase the size of the terminal
4. start a level
5. press 'r' to center the board
6. the board will not get larger, but it will get centered

However, making the terminal smaller than the board never works.

For now this option means that the intro screen is transparent because of a regression bug, although it does not look bad.

## -f:x

`python3 beast.py -f:4`

Adding a number to the -f option creates more padding around a fitted board, but makes a smaller game size. 

With varying terminals sometimes the spacing behaves differently. This option can help with some terminals that might have flickering issues when the default spacing is not big enough to fit the board.

Once again, the terminal can be increased in size after starting the game. Pressing the 'r' key in-game will center the spacing.

## -w:xx

`python3 beast.py -f:4 -w:50`

This specifies a custom board width. 

If this is used at the same time as a -f option, then the custom width will take precedent over the -f width, regardless of the -f:x's width padding. However, an unspecified height means that the fitted padding applies for the height.

The same is true for the -h option.

## -h:xx

`python3 beast.py -f:4 -w:50`

`python3 beast.py -h:28 -w:50`

Same as the -w option, but for height.
