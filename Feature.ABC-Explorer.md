ActionScript 3 bytecode (ABC) format internals can be displayed with ABC explorer tool.

This tool is accessible on Tools menu panel or as a small icon over ActionScript panel,
or from context menu of AS3 scripts. 

<img src="images/features/abcexplorer-access.png" alt="ABC Explorer access" />

The ABC explorer window looks like this:
<img src="images/features/abcexplorer.png" alt="ABC Explorer - script info tab" />


multinames tab:

<img src="images/features/abcexplorer-multinames.png" alt="ABC Explorer - constantpool / multinames tab" />

From the dropdown lis on the top, you can select DoABC tag from current SWF and then 
switch tabs to view different ABC parts.

The parts you can view:
 * Constant pool
   * integer values (int)
   * unsigned integer values (uint)
   * double values (dbl)
   * decimal values (dc) - in case ABC supports it
   * float values (fl) - in case ABC supports it
   * float4 values (fl4) - in case ABC supports it
   * strings (str)
   * namespaces (ns)
   * namespace sets (nss)
   * multinames (mn)   
 * Method infos (mi)
 * Metadata infos (md)
 * Instance infos (ii)
 * Class infos (ci)
 * Script infos (si)
 * Methodbody infos (mb)

Each tab contains list of items of the same type. If the item has subparameters, you can expand the item with plus icon.
The names of each parameter correspond to ABC file format described in the document "ActionScript Virtual Machine 2 (AVM2) Overview" you can find online.

You can use right click context menu to copy title, value or whole row to clipboard.
Also "Show in main window" action is available for various items which will navigate you to the item on ActionScript tab in the FFDec window.

<img src="images/features/abcexplorer-cmenu.png" alt="Context menu" />

Since FFDec version 21, there is new button at upper right corner to Clean ABC.
ABC cleaning means removing all items which are not referenced by any script.
The button is enabled only when there is at least one such nonreferenced item.