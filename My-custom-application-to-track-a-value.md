I am going to track a value from a sampledSet

** Copying the existing sampleSets code
Copy the src code of the sampledSets

```bash
mkdir trackValues
cp trackValues
cp -r $FOAM_SRC/sampling/sampledSet/sampledSet .
mv sampledSet trackLine
cp -r $FOAM_SRC/sampling/sampledSet/sampledSets .
mv sampledSets trackLines
mkdir Make
touch Make/files; touch Make/options
```
In 'files' we have to write:
```cpp
trackLine/trackLine.C
trackLines/trackLines.C
trackLines/trackLinesGrouping.C
trackLines/trackLinesTemplates.C
LIB = $(FOAM_USER_LIBBIN)/libtrackFunctionObject
```
In 'options' we have to write:
```cpp
EXE_INC = \
    -I$(LIB_SRC)/fileFormats/lnInclude \
    -I$(LIB_SRC)/surfMesh/lnInclude \
    -I$(LIB_SRC)/finiteVolume/lnInclude \
    -I$(LIB_SRC)/meshTools/lnInclude \
    -I$(LIB_SRC)/triSurface/lnInclude \
    -I$(LIB_SRC)/conversion/lnInclude \
    -I$(LIB_SRC)/lagrangian/basic/lnInclude
LIB_LIBS = \
    -lOpenFOAM \
    -lfileFormats \
    -lsurfMesh \
    -lfiniteVolume \
    -ltriSurface \
    -llagrangian \
    -lmeshTools \
    -lconversion
```

Then we have to replace the old names with the news
```bash
cd trackLine
rename 's/sampledSet/trackLine/' *
sed -i 's/sampledSet/trackLine/g' trackLine.*
cd ../trackLines
rename 's/sampledSets/trackLines/' *
sed -i 's/sampledSets/trackLines/g' trackLine*
sed -i 's/"sets"/"tracks"/g' trackLine*

```
But we have to leave the inherited sample Types as before
```bash
sed -i 's/trackLines::/sampledSets::/g' trackLine*

cd ..
```
Modify the TypeNames of the newly created classes
in trackLines.H 
```cpp
public:
    TypeName("tracks");
```
in trackLine.H
```cpp
public:
    TypeName("trackLine");
```
Then we are ready to compile
```bash
wmake
```

