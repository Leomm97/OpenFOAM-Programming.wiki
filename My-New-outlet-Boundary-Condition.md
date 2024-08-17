This patch boundary condition is programmed in OpenFOAM 8 of the OpenFOAM foundation (openfoam.org).

# Exploring existing bondary conditions
Many of the boundary conditions are derived types. The most basic are: fixedValue, fixedGradient and mixed
```bash
ls $FOAM_SRC/finiteVolume/fields/fvPatchFields/basic
```
With 'grep' we will explore them in OpenFOAM source code
```bash
grep -rl “fixedValue" $FOAM_SRC/finiteVolume/fields/fvPatchFields/derived
```
# Copying an existing boundary condition to a alphaMixedVelocity

First we have to copy an existing BC

```bash
cp -r $FOAM_SRC/finiteVolume/fields/fvPatchFields/derived/variableHeightFlowRateInletVelocity alphaMixedVelocity
mkdir alphaMixedVelocity/Make
cd alphaMixedVelocity
mkdir Make
touch Make/files; touch Make/options
```
Then we have to prepare 'files' and 'options'

In 'files' we have to write:
```bash
alphaMixedVelocityFvPatchVectorField.C
LIB = $(FOAM_USER_LIBBIN)/libalphaMixedVelocity
```

In 'options'
```bash
EXE_INC = \
    -I$(LIB_SRC)/fileFormats/lnInclude \
    -I$(LIB_SRC)/surfMesh/lnInclude \
    -I$(LIB_SRC)/finiteVolume/lnInclude \
    -I$(LIB_SRC)/meshTools/lnInclude
LIB_LIBS = \
    -lOpenFOAM \
    -lfileFormats \
    -lsurfMesh \
    -lfiniteVolume \
   -lmeshTools
```
Then we have to replace all the old names with the news
```bash
rename 's/variableHeightFlowRateInlet/alphaMixed/' *
sed -i 's/variableHeightFlowRateInlet/alphaMixed/g‘ alphaMixedVelocityFvPatchVectorField.*
sed -i 's/fixedValue/mixed/g‘ alphaMixedVelocityFvPatchVectorField.*
```

