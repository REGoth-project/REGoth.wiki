# Current Project status

## Huge list of everything

* [File formats](#file-formats)
* [Daedalus-VM (Scripting)](#daedalus-vm-scripting)
* [World loading](#world-loading)
* [Input](#input)
* [Video](#video)
* [Audio](#audio)
* [UI](#ui)
* [Ports](#ports)
* [Game objects](#game-objects)

### File formats

##### .zen (World)
  * Works
    * Opening ASCII- and BinSafe-Files.
    * Reading WorldMesh-data
    * Reading VobTree
      * zCVob
      * oCMOB
      * oCMobInter
      * oCMobContainer
    * Reading Waynet
  * TODO:
    * Vobs
      * Particle-Effects
      * Other types of Mobs
      * Decals
      * Triggers
      * Ambient-Sounds
      * Movers
      * more?

##### .TEX (Textures)
  * Done

##### .MSH (zCMesh)
  * TODO
    * Remove internal data copy

##### .MDM, MDH, MDL (zCMeshLib, zCMeshSoftSkin)
  * TODO
    * Remove internal data copy

##### .MDS (zCModelPrototype)
  * Works
    * Reading some of the contents of the text-version in Gothic 1
  * TODO
    * Most features. Parser is pretty bare as well.
    * Binary files used by G2 (G1 uses text) not supported at all

##### .MAN (zCModelAni)
  * TODO
    * Remove internal data copy

##### zCMaterial 
  * Done

##### .FNT (zCFont)
  * Wrote some code, but never tested it. Should be working, I guess.
  * TODO
    * Remove internal data copy

##### OU.bin/dat (zCCSLib)
  * Everything needed by the game works. Format is very verbose.

##### .DAT (DATFile)
  * TODO
    * Use a union in the opcodes to make them smaller! (PARStackOpCode)

### Daedalus-VM (Scripting)

##### Code execution
  * Working
    * Interpreting all of the daedalus-instructions
    * Calling functions, stack, etc
    * Calling externals
    * Initializing instances
  * TODO:
    * Classes are described in `Daedalus::registerGothicEngineClasses`, which can be done automatically. The Daedalus-Symbols of the classes are actually in order, so we can just map everything using that, instead of making use of an evil makro.
    * Symbols have unused variables and are very heavy, which could be improved
    * `Externals.cpp` is currently containing **everything** and should be split up.
    * Creating an NPC is pretty messy, as there are externals defined inside some classes in the `Daedalus`-namespace, triggering callbacks to REGoth-code, pre- and post-versions... That can be improved.

