# List of features
## User interface
<img align="right" src="images/features/tagtree.png" alt="Tag tree display"/>

* Ribbon panel with tabs and application icon
* Various graphical skins available
* Tag tree with categories (shapes,sprites,texts,...)
  * Each tag shows character id and optional name taken from ExportAsset or other info
* Tags modifying existing characters tags are placed under the parent node
* Two panel editation
  * original preview in the left panel, editation on the right
* Drag and drop SWF files to main window opens file
* Drag tree item outside of window exports item
* Changing background color of previewed items
* Easy access to application configuration via Settings tab
* Optional classic UI without Ribbon
* Multilanguage support - see [supported languages](Supported-languages)

## Opening files
<img align="right" src="images/features/open.png" alt="Open/Save tab screenshot"/>

* Support for SWF files uncompressed and both Zlib and LZMA compressed
* Both AS1/2 and AS3 files supported
* GFx ScaleForm files support (*.GFX)
* Iggy files support (*.iggy)
* SWC libraries reading support
* Opening SWFs in ZIP compressed archives
* Opening files via Drag and Drop, file context menu or standard association
* Allows opening more than one file at once (Single app instance on Windows)
* Reload button for reading file again
* List of recently opened files
* Opening binary files to search SWFs inside them
* SWF files hidden in DefineBinaryData tags can be opened (decryption support for Mochicrypt and Harman AIR)
* Open other SWF files loaded during playback - can bypass many loaders
* Open ActionScript byte code files (*.ABC)
* Create new SWF files
* Harman AIR encrypted SWFs support

## Displaying SWF objects
<img align="right" src="images/features/display.png" alt="SWF Display screenshot (MorphShape)" width="250" />

* SWF header
* **Shapes** (`DefineShape1-4` tags)
* **MorphShapes** (`DefineMorphShape1-2` tags)
* **Sprites** (`DefineSprite` tag)
* **Buttons** (`DefineButton1-2` tags)
  * Show individual `BUTTONRECORD` items
* **Texts** (`DefineText1-2`, `DefineEditText` tags, No TLF support)
* **Images** (`DefineBits`, `JPEGTables`, `DefineBitsJPEG2-4`, `DefineBitsLossless1-2`, `DefineExternalImage1-2`, `DefineSubImage` tags)
  * JPEG, lossless, PNG, GIF, JPEG-XR, DDS
* **Fonts** (`DefineFont1-3`, `DefineCompactedFont`, `DefineFontInfo1-2`, `DefineFontName` tags)
  * Name, Characters preview, ascent, descent, leading, bold/italic flags
* **Video** (`DefineVideoStream`, `VideoFrame` tags)
* **Sound** (`DefineSound`, `SoundStreamHead1-2`, `SoundStreamBlock` tags)
  * Show basic codec info
  * Display sound wave form
* **BinaryData** (`DefineBinaryData` tag)
* **Scripts** (`DoABC`, `DoABC2`, `DoInitAction`, `DoAction`, `DefineButton` tags, `BUTTONCONDACTION`, `CLIPACTIONRECORD`)
  * ActionScript source, P-code, Hex, Constant pool, Control Flow Graph, Display file offset (AS2)
* **Frames** (`ShowFrame`, `PlaceObject1-4` tags, `RemoveObject1-2`)
  * Depth state panel
* **Scenes** (`DefineSceneAndFrameLabelDataTag` tag)
* Whole SWF preview
* Hexadecimal dump view of all tags / SWF nodes
  * color hilighting
  * text search
  * jump to resources view
* Create Snapshot of displayed object to clipboard
* Easy Folder view with tag previews
* Basic tag info panel
* Special folder for Unknown and Errored tags
* Highlighting selected fillstyle or linestyle for shapes/morphshapes

## Exporting SWF objects
<img align="right" src="images/features/export2.png" alt="Export dialog" width="250" />

* Whole SWF
  * FLA, XFL
  * Internal XML format
    * Optionally external AS1/2, images, DefineSound
  * Java code
  * SWC library
  * XAML
* **Shapes** (`DefineShape1-4` tags)
  * SVG (limited), PNG, HTML 5 Canvas, BMP, SWF, AS3 graphic commands
* **MorphShapes** (`DefineMorphShape1-2` tags)
  * SVG (limited), HTML 5 Canvas, SWF, GIF, AVI, animated WEBP, APNG
    * Select duration of animation
  * Frames: SVG (limited), PNG, BMP, WEBP
    * Select number of frames (or just start+end)
* **Sprites** (`DefineSprite` tag)
  * PNGs, BMPs, GIF, AVI, SVG(limited), HTML 5 Canvas, PDF, SWF, WEBP, animated WEBP, APNG
* **Buttons** (`DefinButton1-2` tags)
  * PNG, BMP, SVG, SWF, WEBP
* **Texts** (`DefineText1-2`, `DefineEditText` tags, No TLF support)
  * Plain text, FFDec formatted text, SVG
* **Images** (`DefineBits`, `JPEGTables`, `DefineBitsJPEG2-4`, `DefineBitsLossless1-2` tags)
  * JPEG, PNG, BMP, WEBP
* **Fonts** (`DefineFont1-3`, `DefineCompactedFont` tags)
  * TrueType (TTF), Web font (WOFF)
* **CFF Fonts** (`DefineFont4` tag)
  * raw CFF export
* **Video** (`DefineVideoStream`, `VideoFrame` tags)
  * FLV format without audio
* **Sound** (`DefineSound`, `SoundStreamHead1-2`, `SoundStreamBlock` tags)
  * MP3, WAV, FLV
* **BinaryData** (`DefineBinaryData` tag)
* **Scripts** (`DoABC`, `DoABC2`, `DoInitAction`, `DoAction`, `DefineButton` tags, `BUTTONCONDACTION`, `CLIPACTIONRECORD`)
  * ActionScript, P-code, P-code with hex, hex, P-code GraphViz, Hex, Constants, ActionScript method stubs
  * optional all to single file export
  * Export to ABC file
  * Export assets assigned to classes with use of `[Embed]` tag
* **Frames**
  * PNGs, BMPs, GIF, AVI, SVG(limited), HTML 5 Canvas, PDF, WEBPs, animated WEBP, APNG
  * Exporting subsprite animation - select how much frames to export
* **SymbolClass/ExportAssets**
  * CSV
* Option to select export Zoom level
* Option to ignore background color on export (make it transparent)

## Exporting to FLA format
<img align="right" src="images/features/exportfla.png" alt="Export menu"/>

Flash CS 5, CS 5.5, CS 6 and CC FLA document format (compressed or uncompressed XFL).
Also Flash CS 4, CS 3, Flash 8, MX 2004, MX, Flash 5 downto 2 and FutureSplash Animator document formats (binary).
* **Shapes** (`DefineShape1-4` tags)
* **MorphShapes** (`DefineMorphShape1-2` tags)
  * shape tweens
* **Sprites** (`DefineSprite` tag)
* **Buttons** (`DefineButton1-2` tags)
* **Texts** (`DefineText1-2`, `DefineEditText` tags, No TLF support)
* **Images** (`DefineBits`, `JPEGTables`, `DefineBitsJPEG2-4`, `DefineBitsLossless1-2` tags)
* **Fonts** (`DefineFont1-3` tags, `DefineFont4` tag)
* **Video** (`DefineVideoStream`, `VideoFrame` tags)
* **Sound** (`DefineSound`, `SoundStreamHead1-2`, `SoundStreamBlock` tags)
* **Scripts** (`DoABC`, `DoABC2`, `DoInitAction`, `DoAction`, `DefineButton`, `SymbolClass`, `ExportAssets` tags, `BUTTONCONDACTION`, `CLIPACTIONRECORD`)
* **BinaryData** (`DefineBinaryData` tag)
* **Frames** (`ShowFrame`, `PlaceObject1-3` tags, `PlaceObject4` including AMF3 instance metadata, `RemoveObject1-2`)
  * Simple tween detection
  * Detecting scripts on AS3 timeline
* **Background color** (`SetBackgroundColor` tag)
* **Scenes** (`DefineSceneAndFrameLabelDataTag` tag)

## Exporting to ActionScript projects
SWF files with AS3 content without items placed on main timeline.
* FlashDevelop project
* IntelliJ IDEA project
* VS Code project

## ActionScript Debugger
<img align="right" src="images/features/debugger.png" alt="Debugger" width="250"/>

* Add breakpoints
* Step into, step over
* List variables, registers
* Change variable values on runtime
* Show AS1/2 constantpool
* Show trace calls
* Show variable details - scope, flags, trait
* Add watch
* Display call stack
* Special P-code debugging - step P-code lines
* Show call stack and use double click to switch stack frames
* Dialog with list of breakpoints and their status
* Debug session switching (when multiple clients are connected)
* Both AS1/2 and AS3 support
* Two modes:
  * a) Debugging via standalone debug flash player via Debug button
  * b) Debugging via listening - debug in any remote player, like in web browser
* Works on SWFs without debugging enabled too
  * debug info is injected either automatically (for Debug button mode)
    or via context menu "Prepare for debugging"

## Editing SWF objects
<img align="right" src="images/features/edit.png" alt="Editing text"/>

* Import whole SWF
  * import from internal XML format
* **Shapes** (`DefineShape1-4` tags)
  * replacing with image (JPG, PNG, GIF, BMP, WEBP)
  * import SVG file
  * editing shape points
  * transforming
  * changing gradient/bitmap placement using handles
* **MorphShapes** (`DefineMorphShape1-2` tags)
  * importing start/end SVG file
  * replacing with previously exported animated SVG file
  * editing shape points
  * transforming
  * changing gradient/bitmap placement using handles
* **Sprites** (`DefineSprite` tag)
  * replacing with image (JPG, PNG, GIF, BMP, WEBP or animated GIF, APNG, WEBP)
  * transforming
* **Buttons** (`DefineButton1-2` tags)
  * transforming
* **Texts** (`DefineText1-2`, `DefineEditText` tags, No TLF support)
  * Editing texts and parameters (+align,move left/right buttons, optional autosave editor mode)
  * Convert text tag type
  * Convert to shape
* **Images** (`DefineBits`, `DefineBitsJPEG2-4`, `DefineBitsLossless1-2`, `DefineExternalImage1-2`, `DefineSubImage` tags)
  * replacing (Note: `DefineBits` is replaced with `DefineBitsJPEG2`)
  * replacing with JPG, PNG, GIF, BMP or WEBP
* **Fonts** (`DefineFont1-3`, `DefineCompactedFont`, `DefineFontInfo1-2`)
  * adding new characters, replace existing characters, changing bold/italic/ascent/descent/leading/name attributes
  * selecting import Font Face
  * importing from TTF file
* **Sound** (`DefineSound`, `SoundStreamHead1-2`, `SoundStreamBlock` tags)
  * replacing with WAV or MP3
* **BinaryData** (`DefineBinaryData` tag)
  * replacing
* **Scripts** (`DoABC`, `DoABC2`, `DoInitAction`, `DoAction` tags. `DefineButton`, `BUTTONCONDACTION`, `CLIPACTIONRECORD` actions)
* **Frames** (`PlaceObject1-4`)
  * transforming placed objects
* **Metadata tag**
* **Other tags**
  * editing parameters via tree editor
* Adding new tags and frames
* Adding multiple tags of the same type
* Create tags from files
* Editing instance metadata (AMF3) in `PlaceObject4` tag
* SWF header
  * Changing width/height of SWF, SWF version or framerate
  * Changing compression type
  * Changing framecount (does not apply to real number of `ShowFrame` tags)
* Bulk import texts, scripts, images, shapes, movies, sounds
* Auto preview when editing shapes, morphshapes or placeObjects

## Editing ActionScript
<img align="right" src="images/features/editas.png" alt="Editing ActionScript" width="400" />

* Displaying ActionScript code on the left, p-code on the right
* Clicking AS item hilights position in p-code and vice-versa
* Editing existing actions P-code, direct ActionScript editing
  * Editing AS directly is experimental and some features may not work yet.
* Optional editing AS3 scripts through Flex SDK (unstable)
* AS3 P-code: Syntax is based on RABCDasm. See its homepage for details.
  * constant pool is updated automatically
  * popup documentation for each instruction and code part (AS3 only)
  * now with editing metadata
* AS3: Find multiname declaration with Ctrl+click (Local register, types, etc. too)
  * Navigates through different classes or up to definition in playerglobal/airglobal file
* AS3: Find multiname usages (Ctrl+U)
* AS1/2: Ctrl+click - Go to declaration of variables, registers
* AS1/2/3: Basic code completion after typing dot
* Easy editing obfuscated names with paragraph syntax (`§ while§`, `§in+v-%§`)
* Easy editing colliding names with hash syntax (`item#1`)
* Special instructions to handle unstructured code (`§§pop()`, `§§push(x)`)
* Adding new AS3 classes
* Adding new AS1/2 classes, frame/instance/button scripts
* Show P-code graph (using GraphViz)
* Adding new AS3 trait
* Remove AS3 trait
* Choose whether to use Flash (`playerglobal.swc`) or AIR (`airglobal.swc`) library
* Highlights variable occurrences over whole file (and on scroll bar)
* Highlights errors as you type

## Tools
<img align="right" src="images/features/soleditor.png" alt="Builtin proxy" width="400" />

* Search text in ActionScript source or text tags (can use regular expression)
  * Option to load previous search results
* Search by all P-code files (AS1/2 only)
* Go to Document class (AS3)
* [Search memory](Feature.Search-memory)
  * Search SWFs in other processes memory
* Deobfuscation
  * AS3 P-code deobfuscation (Few technics to remove dead code inserted by obfuscators)
  * Globally rename identifier
  * Rename invalid identifiers (Obfuscators often use wrong characters in identifiers)
  * Rename colliding identifiers (Obfuscators use same names for methods, only with different namespace)
* [ABC Explorer](Feature.ABC-Explorer)
  * Show ActionScript bytecode (AS3) internals
* [SOL Cookies editor](Feature.SOL-cookies-editor)
  * Editor for Flash Shared Objects - SOL cookies
* [Proxy](Feature.Proxy)
  * **REMOVED** - this feature is no longer available
  * Configure your browser to use our proxy
  * Proxy sniffs http communication and searches for SWF files
  * Found SWF files can be edited in place and then served via proxy again

## Settings

* Automatic deobfuscation
  * Application can automatically remove dead code and other obfuscated code. This is off by default as it can break decompilation of regular files.
* Simplify Expressions
  * Complex (often obfuscated) expressions are simplified to (usually)one value to make code more clear
* Parallel SpeedUp
  * Application can use parallel approach (threads) for reading SWF/decompilation to be faster
* Disable decompilation
  * AS decompilation can be disabled so only P-code is visible. This can be used if decompilation takes much time for example.
* Highlight document class on startup
  * FFDec can jump directly to AS3 document class after SWF opening
* Auto rename identifiers
  * On SWF opening, automatically execute "rename invalid identifiers" operation
* Open loaded SWFs while playing
  * If you run SWF with Run command in the menu or display in FlashPlayer in the FFDec, all SWFs which are loaded inside ActionScript while run will be then opened in FFDec. This applies to encrypted SWFs loaded from DefineBinaryData tags too. Useful for any kind of AS3 loader.
* Flatten ActionScript packages
  * ActionScript packages can be displayed either in package tree or in so called flattened mode, in which each package is shown as single line.
* Add FFDec to SWF files context menu
  * On windows platform, this can add "Open with FFDec" right click context menu to windows explorer
* Change language
* Advanced configuration for experts

<img src="images/features/settings2.png" alt="Settings panel"/>

## Tag list view
<img align="right" src="images/features/taglist.png" alt="Tag list view" width="250" />

* Special mode where you see exactly how tags are ordered in the SWF file
* You can easily switch between this mode and Resources (folders) view
* Tag can be added at exact position
* Allows moving tags with drag and drop

<br clear="all">

## Simple editor view
<img align="right" src="images/features/simpleeditor.png" alt="Simple editor view" width="300" />

View used to edit flash timeline. It resembles Flash Pro (or Animate).

* Easily move objects on the stage – just click and drag
* Select multiple objects via drawing a rectangle and edit them together
* Double click movie clip to edit sub-items
* Inspect timeline of each individual movie clip
* Add new frames by right clicking on the desired depth.
* Drag and drop new objects from library to stage
* Edit instance properties
  * Position and size
  * Color effect
  * Visibility, tween/video ratio, blending, cache as bitmap
  * Filters (Blur, Drop shadow, Glow, Bevel, Gradient Glow, Gradient Bevel, Adjust color, Convolution)
    * Convolution filter has couple of presets defined (Sharpen, Emboss, Edge detection, ...)
* Edit document properties (Compression, SWF version, Encrypted flag, GFX flag, Frame rate, Display rect, Background color)
* Transform tool
* Undo / redo feature

## Editor tools
<img align="right" src="images/features/editortools.png" alt="Context menu" width="400" />

* Horizontal and vertical ruler
* Guides
  * Created by dragging from ruler area
  * Can be locked in place
  * Customizable color
  * Configurable snap accuracy
* Grid
  * Configurable spacing
  * Customizable color
  * Optionally show over objects
  * Configurable snap accuracy
* Snapping
  * Snap to Guides
  * Snap to Grid
  * Snap to Objects
  * Snap to Pixels
  * Snap Align - Configurable stage border, object spacing, center alignment

## Other

<img align="right" src="images/features/contextmenu.png" alt="Context menu" width="400" />

* Displaying tags coming from imported assets
* Removing tags or other items
* Move tag to specified position with select position dialog
* Move or copy tag to another SWF
* Copy tags to tag clipboard and paste them elsewhere
* Cloning tags and frames
* Replacing character references
* Enable debugging on SWF file - inject line/file information (commandline)
* [Commandline arguments](Commandline-arguments) support
* Enable/disable subsprite animation
* Hilighting shape records and edge info display
* Macromedia Generator (.swt) files support
* Font normalization
* Configuration stored in TOML format
* Show item in Flash player context menu
* Create tween between PlaceObject tags on same depth
  * Set easing (range -100 to 100 or via bezier curve)
* Custom SWF profiles
  * Special handling of certain SWF kinds (tags, actions, ...)
  * Set profile for the SWF
  * Autodetect needed profile on SWF open
  