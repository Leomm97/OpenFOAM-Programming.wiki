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
Comment the flowRate_ variable that we do not need.
```bash
nano alphaMixedVelocityFvPatchVectorField.H
```
```cpp
    // Private Data

        //- Inlet integral flow rate
        //autoPtr<Function1<scalar>> flowRate_;
```
Comment the flowRate_ implementation that we do not need in all the constructors
```bash
nano alphaMixedVelocityFvPatchVectorField.C
```
```cpp
Foam::alphaMixedVelocityFvPatchVectorField
::alphaMixedVelocityFvPatchVectorField
(
    const fvPatch& p,
    const DimensionedField<vector, volMesh>& iF
)
:
    mixedFvPatchField<vector>(p, iF),
    //flowRate_(),
    alphaName_("none")
{
}
```
Hide the functionality that we don't need now in UpdateCoeffs()
We can hide the part of the function with /* at the begining and */ at the end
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
Compile the boundary condition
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
## Include new variables in the new boundary condition
Create the variables that we need. We will need a relation between the flow and the velocity.
Create also a variable to set the maximum value of valueFraction (a value between 0 and 1).
We declare the variables in the alphaMixedVelocityFvPatchVectorField.H file
```cpp
class alphaMixedVelocityFvPatchVectorField
:
    public mixedFvPatchVectorField
{
    // Private Data

        //- Inlet integral flow rate
        //autoPtr<Function1<scalar>> flowRate_;

        //- Name of the phase-fraction field
        word alphaName_;

        // - ScalarList profile
        scalarList flowCurve_;
        scalarList UCurve_;
        vector UDir_;
        scalar maxVFraction_;

public:
//(...)
```
Then we have to implement these variables in the constructors, in the alphaMixedVelocityFvPatchVectorField.C file.
The constructor in charge of reading from dictionary should look like this

```cpp
Foam::alphaMixedVelocityFvPatchVectorField
::alphaMixedVelocityFvPatchVectorField
(
    const fvPatch& p,
    const DimensionedField<vector, volMesh>& iF,
    const dictionary& dict
)
:
    mixedFvPatchField<vector>(p, iF, dict),
    //flowRate_(Function1<scalar>::New("flowRate", dict)),
    alphaName_(dict.lookup("alpha")),
    flowCurve_(dict.lookup("flowCurve")),
    UCurve_(dict.lookup("UCurve")),
    UDir_(dict.lookupOrDefault<vector>("UDirection",vector::zero)),
    maxVFraction_(dict.lookupOrDefault<scalar>("maxVFraction",1.0))
{
    if(UDir_ == vector::zero) {
         //get patch normal vector
    }
    if(flowCurve_.size() != UCurve_.size()) {
		//WarningIn
		error err_("alphaMixedVelocity: Sizes do not match\n");
		err_<< "Size flowCurve= " << flowCurve_.size() << " does not match with "
		<< "Size UCurve = " << UCurve_.size();
		err_.exit();
	}
	if(UCurve_.size() == 0) {
		//WarningIn
		error err_("alphaMixedVelocity: Size should be nonzero\n");
		err_<< "Size uProfile = " << UCurve_.size();
		err_.exit();
	}
}
```
Then, the arrangement of the other constructors is pretty straightforward, for example:
```cpp
Foam::alphaMixedVelocityFvPatchVectorField
::alphaMixedVelocityFvPatchVectorField
(
    const alphaMixedVelocityFvPatchVectorField& ptf,
    const fvPatch& p,
    const DimensionedField<vector, volMesh>& iF,
    const fvPatchFieldMapper& mapper
)
:
    mixedFvPatchField<vector>(ptf, p, iF, mapper),
    //flowRate_(ptf.flowRate_, false),
    alphaName_(ptf.alphaName_),
    flowCurve_(ptf.flowCurve_),
    UCurve_(ptf.UCurve_),
    UDir_(ptf.UDir_),
    maxVFraction_(ptf.maxVFraction_)
{}
```
use *wmake* again to compile succesfully our BC. At this point, the new variables has no function at all, it is a good idea to test again if it still working. Clean the case, and edit the U/outlet with the new variables
```cpp
    outlet
    {
        //type            zeroGradient;
        type            mixed;
        refValue        uniform (4 0 0);
        refGradient     uniform (0 0 0);
        valueFraction   uniform 0.5;
        flowCurve       3(0 20 75);
        UCurve          3(0 3.0 5.0);
        //value           uniform (0 0 0);
    }
```
Then you should good to test the case again. The results remain the same yet.

## Implement the new boundary condition
In the UpdateCoeffs() function, we previously commented most of the content
