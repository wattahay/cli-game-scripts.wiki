As opposed to running in a GUI-based Terminal application.

Ideally, a big point of a script like this game would be to use it without a GUI.

Fonts used in the console are limited to 512 characters, which excludes the ones included in this game.

Conceivably one would:

1. add the right characters to a custom font file, within the 512.
2. change the codes in the script to use the ones used in the custom font file

The fonts I have encountered  are in psf format. In my few attempts, FontForge as been unable to recognize these in psf or psf.gz formats.

The steps to accomplish this might be numerous like:

1. convert psf font to bdf
2. convert bdf to ttf
3. customize font with fontforge
4. convert ttf to bdf
5. convert bdf to psf
6. gzip psf to gz
7. alter numbers in the script

Once this was done, the process of using the script in the console might look like this:

1. custom font file included in repo
2. setfont -o fontfilename.psf / bdf?
2. setfont fontfilename
3. setfont -h14 / -h16 / -h18 / -h20 / -h22 / -h32
4. setfont -d

This would require no admin privileges, but it might require added attention to licensing.

On Fedora:

`ls /usr/lib/kbd/consolefonts`

### Font size in the console

`setfont -d`

(doubles the font size)

`setfont -h32`

(sets font size to 32)