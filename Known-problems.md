This is list of well known problems which FFDec has and it's hard to fix.
* **FLA Export is taking too long when shapes are complex** (#2154) - you can disable shape fixing in advanced settings
* **FLA Export of shapes and morphshapes - missing fills, etc.** (#2151, #2161, #2165, #2169)
* **Iggy file format - many its variants cannot be handled by FFDec** (#1442, #2002)
* **Mac - when run as app - file open dialogs do not see any files** (#1754, #2075) - you can use drag and drop to open SWF files or you can run ffdec.sh from downloaded zip file instead of using app
* **FFDec.exe not properly launching on some configurations** (#1705,#2053, #2078) - in such case, please run ffdec.bat or ffdec.jar instead of the exe.
* **The viewer shows tiny spaces between adjacent shapes/fills** (#1826) - so called "conflation artifacts" caused by antialiasing and the way how FFDec renders shapes