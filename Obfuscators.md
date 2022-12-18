This page contains list of obfuscators with a description of some tricks they use and how FFDec handle it.

## Method of testing

We tried to generate "secure" versions of our AS1/2 and AS3 testing SWFs ([as2.swf] and [as3.swf]) in demo versions of various tools using most aggresive options.
For purpose of AS decompilation check, we did not enable identifiers renaming and also did not enable loader (when not required).
Also we did not consider domain locking or such features that prevent loader open SWF.

For easy results checking, we decompiled code first without automatic deobfuscation and then with, and compared results.
If the code still contains §§ instructions, it means deobfuscation needs to be improved.

When secured SWF contained a loader, FFDecs feature "Open loaded SWFs while playing" was used to get the SWF inside.

## Tested software
(in alphabetical order)
- Amayeta SWF Encrypt 7.0 Trial
- BIS Guard Flash Antidecompiler 7.3 Trial
- DComSoft SWF Protector 4.0.265.0 Demo
- DoSWF 5.5.0 Professional Unregistered
- Eramsoft Flash Secure Optimizer 2.4.11 Demo
- Eramsoft SWF Defender 1.3.19 Demo
- Kindi Software secureSWF 4.6 Demo
- Leawo SWF Encrypt 1.2.0.0 Unregistered
- Magic Hills SWF Protection 2.6 Trial

## Tested decompiler
- JPEXS Free Flash Decompiler version 17.0.4 nightly 2332 (2022-12-18)

## Results
### Amayeta SWF Encrypt 7.0 Trial
#### AS1/2
- Uses "state machine" initial section which modifies an obfuscated variable in a loop.
- Jumps to code in other SWF tags (id = 253).
- Has multiple constant pools to hide real variable names.
- No modifications to the real code.

**FFDec result:** Code displayed, just a few obfuscated variable definitions left on the file beginning.

**Needed work:** Just remove obfuscated variables on beginning.

#### AS3
- Modifies code with if simple conditions - `if(true)`, `if (false)`, simple number comparison.
- For some reasons, the obfuscator crashes when attempting to secure AS3 SWFs with higher SWF version. Thus we modified the as3.swf to have version 11.

**FFDec result:** Code displayed

### BIS Guard Flash Antidecompiler 7.3 Trial
#### AS1/2
- Only uses AS3 loader.
- Loaded SWF is not modified in any way.

**FFDec result:** Code displayed

#### AS3
- Only uses loader.
- Loaded SWF is not modified in any way.

**FFDec result:** Code displayed

### DComSoft SWF Protector 4.0.265.0 Demo
#### AS1/2
- Adds obfuscated variable declaration on the beginning.
- Modifies code with if (true), if (false) conditions.

**FFDec result:** Code displayed, just the obfuscated variable definition left on the file beginning.

**Needed work:** Just remove obfuscated variable on beginning.

#### AS3
- Only uses loader.
- Loaded SWF is not modified in any way.

### DoSWF 5.5.0 Professional Unregistered
#### AS1/2
- This software does not handle AS1/2 files

#### AS3
- Uses loader
- Loaded SWF is modified with checks for DoSWF definitions inside `MovieClip`
  and base SWF via `ApplicationDomain.currentDomain.hasDefinition`.

**FFDec result:** 
Checks for DoSWF definitions are not removed and thus creating various problems including `§§push`, `§§pop` instructions.
Also few `try..finally` clauses not properly handled

**Needed work:** Manually removing the DoSWF checks using P-code editor. Fix `try..finally` clauses.

### Eramsoft Flash Secure Optimizer 2.4.11 Demo
#### AS1/2
- Modifies code with various if conditions, uses many different operations like &, ord, getTimer or number comparison.
- Has multiple constant pools to hide real variable names.

**FFDec result:** Code displayed

#### AS3
- Modifies code with conditions `if(false) return;`

**FFDec result:** Code displayed

### Eramsoft SWF Defender 1.3.19 Demo
- same as Eramsoft Flash Secure Optimizer

### Kindi Software secureSWF 4.6 Demo
#### AS1/2
- Modifies code with if conditions based on operations like &, ^ or comparison on numbers.

**FFDec result:** Code displayed. some pushed values like true/false is left in the code.

**Needed work:** Removing pushed true/false left.

#### AS3
- Modifies code with checks for undefined registers.
- Adds some dead code.

**FFDec result:** Code displayed, `try..finally` clause can be damaged. Also some nested while(true) loops added where they should not be.
I also think that the while(true) loops adding is a bug in the secureSWF as debug flash player shows stack unbalanced error for this method.

**Needed work:** Fix `try..finally` clauses. Fix nested loops, but how?

### Leawo SWF Encrypt 1.2.0.0 Unregistered
#### AS1/2
- Uses initial section with function call assigned to an obfuscated variable then comparing the variable.
- Has multiple constant pools to hide real variable names.
- No modifications to the real code.

**FFDec result:** Code displayed, just the obfuscated variable definition left on the file beginning.

**Needed work:** Just remove obfuscated variable on beginning.

#### AS3
- Modifies code with if simple conditions - `if(true)`, `if (false)`, simple number comparison.

**FFDec result:** Code displayed

### Magic Hills SWF Protection 2.6 Trial
#### AS1/2/3
- Only uses multilevel AS3 loader.
- Loaded SWF is not modified in any way.

**FFDec result:** Code displayed

[as2.swf]:https://github.com/jindrapetrik/jpexs-decompiler/raw/master/libsrc/ffdec_lib/testdata/as2/as2.swf
[as3.swf]:https://github.com/jindrapetrik/jpexs-decompiler/raw/master/libsrc/ffdec_lib/testdata/as3/as3.swf