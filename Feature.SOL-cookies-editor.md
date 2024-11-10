Some flash applications leave so called Flash Cookies on your drive - small files with .sol extension which contain data in AMF format. 

FFDec contains editor for such files.
You can run it from Tools menu or as standalone from Start menu on Windows or soleditor.lnk/bat/sh in application directory.

<img src="images/features/soleditor.png" alt="SOL Cookies editor window" />

The editor uses [special syntax for AMF objects](AMF-editor-format), you should check it before editing.

The SOL files location depends on kind of API you are using for plugins (NPAPI or PPAPI).

On the top panel, the editor has standard set of buttons - New/Open/Save/Save as.
Additional are "Open NPAPI" or "Open PPAPI" where you can open SOL file from appropriate folders where they usually reside.

Each SOL file has a "File name" stored in it, so there is text field on the bottom.

SOL files use either AMF version 0 or version 3. When you create new SOL, you can decide which version to use. (Editing later is not possible)