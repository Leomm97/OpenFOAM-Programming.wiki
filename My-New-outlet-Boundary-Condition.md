This patch boundary condition is programmed in OpenFOAM 8 of the OpenFOAM foundation (openfoam.org).

## Exploring existing bondary conditions
Many of the boundary conditions are derived types. The most basic are: fixedValue, fixedGradient and mixed
```bash
ls $FOAM_SRC/finiteVolume/fields/fvPatchFields/basic
```
With 'grep' we will explore them in OpenFOAM source code
```bash
grep -rl “fixedValue" $FOAM_SRC/finiteVolume/fields/fvPatchFields/derived
```
## Copying an existing boundary condition to a alphaMixedVelocity

First we have to copy an existing BC

```bash
cp -r $FOAM_SRC/finiteVolume/fields/fvPatchFields/derived/variableHeightFlowRateInletVelocity alphaMixedVelocity
cd alphaMixedVelocity
mkdir Make
touch Make/files; touch Make/options
```
Then we have to prepare 'files' and 'options'

In 'files' we have to write:
```cpp
alphaMixedVelocityFvPatchVectorField.C
LIB = $(FOAM_USER_LIBBIN)/libalphaMixedVelocity
```

In 'options'
```cpp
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
```
```bash
sed -i 's/variableHeightFlowRateInlet/alphaMixed/g' alphaMixedVelocityFvPatchVectorField.*
```
```bash
sed -i 's/fixedValue/mixed/g' alphaMixedVelocityFvPatchVectorField.*
```
Hide the functionality that we don't need now in UpdateCoeffs()
```bash
nano alphaMixedVelocityFvPatchVectorField.C
```
We can hide the part of the function with /* */
```cpp
    /*scalarField alphap =
        patch().lookupPatchField<volScalarField, scalar>(alphaName_);

    alphap = max(alphap, scalar(0));
    alphap = min(alphap, scalar(1));

    const scalar t = db().time().timeOutputValue();
    scalar flowRate = flowRate_->value(t);

    // a simpler way of doing this would be nice
    scalar avgU = -flowRate/gSum(patch().magSf()*alphap);

    vectorField n(patch().nf());

    operator==(n*avgU*alphap);*/
```

##Compiling our boundary condition
```bash
wmake
```

## Testing our boundary condition
We are going to test our new BC with the weirOverflow tutorial. First we have to copy the tutorial and locate us inside.
```bash
run
cp -r $FOAM_TUTORIALS/multiphase/interFoam/RAS/weirOverflow weirAlphaMixedTest
cd weirAlphaMixedTest
```
We have to edit our controlDict with a library reference to our new compiled BC
```bash
echo 'libs ("libalphaMixedVelocity.so");' >> system/controlDict
```
Update our boundary condition in an outletPatch
```bash
nano 0/U
```
The U outlet field must go like this
```cpp
    outlet
    {
        //type            zeroGradient;
        type            mixed;
        refValue        uniform (4 0 0);
        refGradient     uniform (0 0 0);
        valueFraction   uniform 0.5;
        value           uniform (0 0 0);
    }
```
Save the U field to use later
```bash
mv 0/U 0/U.orig
```
To be able to visualize the field values in the field dictionaries, we have to activate ascii format
To test the simulation, we can reduce the simulation time to 30
```bash
foamDictionary system/controlDict -entry writeFormat -set ascii
foamDictionary system/controlDict -entry endTime -set 30
```
Run your simulation
```bash
./Allrun
```
Check if the boundary condition was written in later times
```bash
grep -A 12 "outlet" 30/U
```
Visualize your results
```bash
paraFoam &
```
With this approach, we can force a subcritic flow at the outlet, but we get an odd air flow which is not natural

<img src=https://github.com/Leomm97/OpenFOAM-Programming/blob/050aba50c6cef265287ab2535f2ab1b8f0ef6b1e/images/weirAlphaMixed1.png alt="Description" width="800" />

Clean the case, make your own adjustments and play again
```bash
rm -r [1-9]*; rm -r log.interFoam
```
## Configure a flow-velocity curve
