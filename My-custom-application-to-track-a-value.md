I am going to track a value from a sampledSet

** Copying the existing sampleSets code
Copy the src code of the sampledSets

```bash
cp -r $FOAM_SRC/functionObjects/field/interfaceHeight sample2Dfields
cd sample2Dfields
mkdir Make
touch Make/files; touch Make/options
```
In 'files' we have to write:
```cpp
sample2Dfields.C
LIB = $(FOAM_USER_LIBBIN)/libsample2DfieldsFunctionObject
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
    -I$(LIB_SRC)/sampling/lnInclude \
    -I$(LIB_SRC)/lagrangian/basic/lnInclude
LIB_LIBS = \
    -lOpenFOAM \
    -lfileFormats \
    -lsurfMesh \
    -lfiniteVolume \
    -ltriSurface \
    -llagrangian \
    -lmeshTools \
    -lsampling \
    -lconversion
```

Then we have to replace the old names with the news
```bash
cd trackLine
rename 's/interfaceHeight/sample2Dfields/' *
sed -i 's/interfaceHeight/sample2Dfields/g' sample2Dfields.*

rename 's/interfaceHeight/sample2Dfields/' *
sed -i 's/interfaceHeight/sample2Dfields/g' sample2Dfields.*

sed -i 's/libfieldFunctionObjects/libsample2DfieldsFunctionObject/g' sample2Dfields.*
```
Adding some variables in phase2Dfields.H

```cpp
class sample2Dfields
:
    public fvMeshFunctionObject,
    public logFiles
{

public:
    enum class modeType
    {
        mag,
        cmpt
    };

protected:
        //- Mode type names
        static const NamedEnum<modeType, 2> modeTypeNames_;

        //- Mode for min/max - only applicable for ranks > 0
        modeType mode_;

        //- Fields to assess min/max
        wordList fieldSet_;
```
Adding some variables in phase2Dfields.C
First in the implementation of modeType
```cpp
template<>
const char* Foam::NamedEnum
<
    Foam::functionObjects::sample2Dfields::modeType,
    2
>::names[] = {"magnitude", "component"};

const Foam::NamedEnum
<
    Foam::functionObjects::phase2Dfields::modeType,
    2
> Foam::functionObjects::fieldMinMax::modeTypeNames_;
```
Then in the constructors
```cpp
// * * * * * * * * * * * * * * * * Constructors  * * * * * * * * * * * * * * //

Foam::functionObjects::sample2Dfields::sample2Dfields
(
    const word& name,
    const Time& runTime,
    const dictionary& dict
)
:
    fvMeshFunctionObject(name, runTime, dict),
    logFiles(mesh_, name),
    alphaName_("alpha"),
    liquid_(true),
    locations_(),
    interpolationScheme_("cellPoint"),
    mode_(modeType::mag),
    fieldSet_()
{
    read(dict);
    resetNames({"height", "position"});
    resetName(typeName);
}


// * * * * * * * * * * * * * * * * Destructor  * * * * * * * * * * * * * * * //

Foam::functionObjects::sample2Dfields::~sample2Dfields()
{}


// * * * * * * * * * * * * * * * Member Functions  * * * * * * * * * * * * * //

bool Foam::functionObjects::sample2Dfields::read(const dictionary& dict)
{
    dict.readIfPresent("alpha", alphaName_);
    dict.readIfPresent("liquid", liquid_);
    dict.lookup("locations") >> locations_;
    dict.readIfPresent("interpolationScheme", interpolationScheme_);
    mode_ = modeTypeNames_[dict.lookupOrDefault<word>("mode", "magnitude")];
    dict.lookup("fields") >> fieldSet_;
    return true;
}
```
Then we are ready to compile
```bash
wmake
```

