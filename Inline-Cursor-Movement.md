When printing to the terminal, practically all terminals will interpret these escape sequences for cursor movements, when using them inline with quoted text.

***

* \033[#A cursor up # lines
* \033[#B cursor down # lines
* \033[#C cursor right # places
* \033[#D cursor left # places

***

* \033[#E cursor down # lines to line start
* \033[#F cursor up # lines to line start

***

* \033[#G cursor to column # from left of terminal
* \033[#;#H cursor to [row #;column #H from top, left of terminal

***

* \033[0J clear terminal after the cursor
* \033[1J clear terminal before the cursor
* \033[2J clear entire terminal

***

* \033[0K clear line after cursor
* \033[1K clear line before cursor
* \033[2K clear whole line

***

* \033[?25l hides the cursor from view
* \033[s save current cursor position
* \033[u return cursor to last saved position

***

* \033[0m resets all formatting, but does not effect cursor position

### Prefix

\033 could be replaced  with \x1B (in this case of Python on Linux).

It is said that \033 is in octal, whereas and \x1B is in hexidecimal, and that \x1B is more native to Linux systems. However, the difference is negligible, and I prefer to use \033 for readability. 
