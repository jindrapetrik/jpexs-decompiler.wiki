This is list of well known problems which FFDec has and it's hard to fix.
* **AS2 decompilation does not detect uninitialized class fields** (#223) - you need to insert them manually
* **FLA export - some shapes may have missing fills** (#503, #1011, #1257, #1902, #1903, #2048)
* **FLA export - morphshapes (shape tween) can be exported incorrectly** (#2031)
* **Problems with secondary monitor** (#1220, #1306, #1768, #1823)
* **Iggy file format - many its variants cannot be handled by FFDec** (#1442, #2002)
* **Mac - when run as app - file open dialogs do not see any files** (#1754, #2075) - you can use drag and drop to open SWF files or you can run ffdec.sh from downloaded zip file instead of using app
* **FFDec.exe not properly launching on some configurations** (#1705,#2053, #2078) - in such case, please run ffdec.bat or ffdec.jar instead of the exe.