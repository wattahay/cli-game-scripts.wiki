As opposed to running in a GUI-based Terminal application.

(I have not tried this yet.)

Ideally, a big point of a script like this game would be to use it in places wear normal GUI application do not function.

Fonts used in the console are very minimal. They typically exclude some characters used in this script.

I'm thinking that the following steps would be ideal.

1. setfont -o fontfilename
2. function adds custom chars to the fontfile
3. setfont fontfilename
4. setfont -d

This would require no admin privileges, but it might require added attention to licensing.

### Font size in the console

`setfont -d`

(doubles the font size)

see [this help post](https://askubuntu.com/questions/1384501/installing-custom-fonts-on-ubuntu-server)

#### choose a .ttf font file

#### convert the .ttf font file

The console does not use .ttf files

`dnf/apt install otf2bdf`

`otf2bdf -p 18 -r 96 -o newfont.bdf oldfont.ttf`

setfont options:

```
       -h H   Override font height.

       -d     Doubles the size of the font, by replicating all of its pixels vertically and horizontally.  This is suitable for high pixel density (e.g. "4k") displays on
              which the standard fonts are too small to be easily legible.  Due to kernel limitations, this is suitable only for 16x16 or smaller fonts.

       -o file
              Save previous font in file.
```