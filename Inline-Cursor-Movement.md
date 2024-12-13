When printing to the terminal with Python, practically all terminals will interpret these escape sequences for cursor movements, when using them inline with text. There are several thorough references online.

### Prefix

It is worth noting that the second half of these sequences are somewhat common between environmental contexts such as the language and operating system). The prefixes on the other hand tend to change more frequently according to context

In Bash, `\e` is understood in printf.

Both `\033` and `\x1b` work in this case of Python on Linux. If you look at the debug stats, you will see that the terminal converts `\003` to `\x1b`.

I prefer to use `\033` for readability.

It is said that `\033` is in octal and `\x1B` is in hexidecimal, and that `\x1B` is slightly more performant.

### Cursor 


* `\033[0m` although it resets all formatting, it does not effect cursor position
* `\033[?7l` takes out line wrap for that line
* `\033[?25l` hides the cursor from view, which seems to only be necessary when the escape sequences are not accompanied by any text.
    * I am not using the question mark as a wild-card here. It is how this sequence is used.
* `\033[s` save current cursor position
* `\033[u` return cursor to last saved position

> Note: `[s` and `[u` are used in combination. They have proven to be surprisingly straight forward.

### Text Spaces

Basic spaces have come in handy for ensuring that a string will write over longer lines of pre-existing text.

### Using `[x;xH`

#### `0` and `1` do the same thing, so use `1` :(

* `\033[0;0H` very top left position of terminal
* `\033[1;1H` very top left position of terminal
* `\033[2;2H` next position down, and next one right

This has facilitated lurking off-by-one errors, because of tweaking a one or zero on different days. Knowing is more than half the battle in this case.

One should assume that `1` is the right place to start for most purposes. It still gets weird when performing math on the numbers.

### Using `[xA`, `[xB`, `[xC`, and `[xD`

#### Again, `0` and `1` do the same thing, so use `1` and `-1`

* `\033[0B` Moves down one line
* `\033[1B` Moves down one line
* `\033[-1B` Stays on the same line

Where you might think that `0` would keep the cursor still, it does not. `-1` (negative one) is how you actually keep the cursor still.

Once again, this has caused problems. Incrementing from `-1` to `1` is not natural.

***

* `\033[#A` cursor up # lines
* `\033[#B` cursor down # lines
* `\033[#C` cursor right # places
* `\033[#D` cursor left # places

***

* `\033[#E` cursor down # lines to line start
* `\033[#F` cursor up # lines to line start

***

* `\033[#G` cursor to column # from left of terminal
* `\033[#;#H` cursor to [row #;column #H from top, left of terminal

***

* `\033[0J` clear terminal after the cursor
* `\033[1J` clear terminal before the cursor
* `\033[2J` clear entire terminal

***

* `\033[0K` clear line after cursor
* `\033[1K` clear line before cursor
* `\033[2K` clear whole line

***

* `\033[?25l` hides the cursor from view
* `\033[s` save current cursor position
* `\033[u` return cursor to last saved position


