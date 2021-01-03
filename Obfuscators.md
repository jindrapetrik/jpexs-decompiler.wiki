## List of obfuscation tools vs FFDec
FFDec can process various kinds of ActionScript obfuscations.  
The decompiler also can go through loaders with its feature "Open loaded SWFs while playing".  
This page contains list of some known obfuscators and how FFDec handle them.  
## Method used
We tried to generate "secure" versions of our AS1/2 and AS3 testing SWFs ([as2.swf] and [as3.swf]) in demo versions of various tools using most aggresive options.  
For purpose of AS decompilation check, we did not enable identifiers renaming. Also we did not consider domain locking or such features that prevent loader open SWF.  
For easy results checking, we decompiled code first without automatic deobfuscation and then with, and compared results. If the code still contains §§ instructions, it means deobfuscation needs to be improved.  


The tools are in alphabetical order of the company.

### Amayeta: SWF Encrypt 7.0
**AS1/2**:  
Loader: Yes  
Loader obfuscated: Yes  
FFDec can handle loader obfuscation: Yes  
FFDec can get loaded SWF: Yes  
Contents obfuscated: No

**AS3**: Cannot try as the app always crashes when trying our AS3 sample

### BISGuard: Flash Antidecompiler 7.3
**AS1/2/3**:  
Loader: Yes  
Loader obfuscated: crucial methods seems to have unstructured code  
FFDec can handle loader obfuscation: No  
FFDec can get loaded SWF: Yes  
Contents obfuscated: No

### DComSoft: SWF Protector 4.0 (Build 4.0.265.0)
**AS1/2**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes  
(sometimes there are few instructions on code start left, but these can be ignored)

**AS3**:
Loader: Yes  
Loader obfuscated: crucial method seems to have unstructured code  
FFDec can handle loader obfuscation: No  
FFDec can get loaded SWF: Yes  
Contents obfuscated: No

### DoSWF 5.5.0
**AS1/2**: Not supported  
**AS3**:  
Loader: Yes  
Loader obfuscated: scripts have conflicting method names  
FFDec can handle loader obfuscation: Yes  
FFDec can get loaded SWF: Yes, but it needs edits  
Contents obfuscated: Various checks for loader classes are done in the SWF  
FFDec can hande obfuscation: No

### Eramsoft: SWF Defender 1.3.19
**AS1/2**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes (few problems in for..in clauses)  

**AS3**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes (single problem in for..continue)

### Eramsoft: Flash Secure Optimizer 2.4.11
**AS1/2**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes  

**AS3**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes (single problem in for..continue)

### Ambiera: irrFuscator 2.2.0
**AS1/2**: not supported  
**AS3**: seems like only renaming identifiers is applied

### Kindi: secureSWF 4.6
Loader: optional  
Loader obfuscated: Yes  
FFDec can handle loader obfuscation: Yes  
FFDec can get loaded SWF: Yes

**AS1/2**:
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes (sometimes push false remains in code)  

**AS3**:
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes (single problem in try..return)  

### Leawo SWF Encrypt 1.2.0.0
**AS1/2**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes (single problem in for..in)  

**AS3**:  
Loader: No  
Contents obfuscated: Yes  
FFDec can handle obfuscation: Yes  

### Magic Hills: SWF Protection 2.6
**AS1/2/3**:  
Loader: Yes  
Loader obfuscated: Yes  
FFDec can handle loader obfuscation: Yes (few empty if false blocks remain)  
FFDec can get loaded SWF: Yes  
Contents obfuscated: No  

## Conclusion
It seems that the decompiler can bypass many existing code obfuscations and go through loaders.
This does not neccessarily mean that the decompiled code is always correct.
We let the readers decide which protector from these is the best for their use.

[as2.swf]:https://github.com/jindrapetrik/jpexs-decompiler/raw/master/libsrc/ffdec_lib/testdata/as2/as2.swf
[as3.swf]:https://github.com/jindrapetrik/jpexs-decompiler/raw/master/libsrc/ffdec_lib/testdata/as3/as3.swf