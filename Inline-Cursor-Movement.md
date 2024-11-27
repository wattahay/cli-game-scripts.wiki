When printing to the terminal, practically all terminals will understand these inline cursor movements using these escape sequences.

* \033[#A cursor up # lines
* \033[#B cursor down # lines
* \033[#C cursor right # places
* \033[#D cursor left # places

***

* \033[#E cursor down # lines to line start
* \033[#F cursor up # lines to line start

***

* \033[#G cursor to column # from left of terminal
* \033[#,#H cursor to row #,column # from top, left of terminal

***

* \033[0J clear terminal after the cursor
* \033[1J clear terminal before the cursor
* \033[2J clear entire terminal

***

* \033[0K clear line after cursor
* \033[1K clear line before cursor
* \033[2K clear whole line

***

* \033[s save current cursor position
* \033[u return cursor to last saved position

***

### Prefix

\033 could be replaced in this case with \x1B
