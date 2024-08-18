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
Make sure the write() function does write all the fields
```cpp
void Foam::alphaMixedVelocityFvPatchVectorField::write
(
    Ostream& os
) const
{
    fvPatchField<vector>::write(os);
    //writeEntry(os, flowRate_());
    writeEntry(os, "alpha", alphaName_);
    writeEntry(os, "refValue", refValue());
    writeEntry(os, "refGradient", refGrad());
    writeEntry(os, "valueFraction", valueFraction());
    writeEntry(os, "value", *this);
}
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
        type            alphaMixedVelocity;
        alpha           alpha.water;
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
   //Make sure value is readed
    if (dict.found("value"))
    {
        fvPatchVectorField::operator=
        (
            vectorField("value", dict, p.size())
        );
    }
    else
    {
        fvPatchVectorField::operator=(this->patchInternalField());
    }
    //is vector direction of the velocity outlet is not provided, take the average normal to the patch
    if(UDir_ == vector::zero) {
         UDir_= gSum(patch().Sf())/gSum(patch().magSf());
    } else {
         UDir_=UDir_/mag(UDir_);
    }
    //The flow-velocity curve must have one non negative pair of values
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
    if(min(UCurve_)<0 || min(flowCurve_)<0) {
        error err_("alphaMixedVelocity: algorith does not support negative flow or velocity that implies backflow\n");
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
Make sure the write() function implements the new variables
```cpp
void Foam::alphaMixedVelocityFvPatchVectorField::write
(
    Ostream& os
) const
{
    fvPatchField<vector>::write(os);
    //writeEntry(os, flowRate_());
    writeEntry(os, "alpha", alphaName_);
    writeEntry(os, "refValue", refValue());
    writeEntry(os, "refGradient", refGrad());
    writeEntry(os, "valueFraction", valueFraction());
    writeEntry(os, "value", *this);
    writeEntry(os, "flowCurve", flowCurve_);
    writeEntry(os, "UCurve", UCurve_);
    writeEntry(os, "UDirection", UDir_);
    writeEntry(os, "maxVFraction", maxVFraction_);
}
```
use *wmake* again to compile succesfully our BC. At this point, the new variables has no function at all, it is a good idea to test again if it still working. Clean the case, and edit the U/outlet with the new variables
```cpp
    outlet
    {
        //type            zeroGradient;
        type            alphaMixedVelocity;
        refValue        uniform (4 0 0);
        refGradient     uniform (0 0 0);
        valueFraction   uniform 0.5;
        flowCurve       3(0 20 75);
        UCurve          3(0 3.0 5.0);
        alpha             alpha.water;
        //value           uniform (0 0 0);
    }
```
Then you should good to test the case again. The results remain the same yet.

## Implement the new boundary condition
In the UpdateCoeffs() function, we previously commented most of the content.
Two functionalities will be implemented

1. Flow-velocity curve

The relation between flow and velocity can be obtained by the equations of Manning or Chezy, for channels.
This curve will be readed as a list of *flowCurve* and *UCurve*

<img src=https://github.com/Leomm97/OpenFOAM-Programming/blob/1883e665f28a42f10a1cbcd2ff208da13c8ac8c0/images/flowVelocityCurve.png alt="Flow-Velocity" width="500" />

2. Gradient relaxation

In the inherited mixed condition, the valueFraction of 0 means the dominance of the gradient value (if the gradient iz zero, it means "zeroGradient" condition). The valueFraction of 1 is equivalent to the fixedValue condition. For this implementation we have chosen to assing a value *reduction* of 10% for the air and 100% for the water. With the variable maxVFraction, we can control the global valueFraction of the field, which is going to be multiplied by the factor of value dominance *ureduction*

<img src=https://github.com/Leomm97/OpenFOAM-Programming/blob/5f6f5891b7dd0cff58bfc49ec54e65f8d019519c/images/gradientRelaxation.png alt="Gradient-relaxation" width="500" />

UpdateCoeffs() must be like this
```cpp

void Foam::alphaMixedVelocityFvPatchVectorField
::updateCoeffs()
if (updated())
    {
        return;
    }
    //Flow-velocity curve
    const fvsPatchField<scalar>& aphip =
		patch().lookupPatchField<surfaceScalarField, scalar>("alphaPhi0.water");
    scalar actualFlow = gSum(aphip);
    scalar actualU(0.0);

    label nc = flowCurve_.size()-1;
    bool insideCurve(false);
		label j;
		for(j=1;j<=nc;j++) {
            if(actualFlow < flowCurve_[j] && actualFlow > flowCurve_[j-1]) 
			{
			actualU = UCurve_[j-1]+
					(UCurve_[j]-UCurve_[j-1])/(flowCurve_[j]-flowCurve_[j-1])*
					(actualFlow - flowCurve_[j-1]);
			insideCurve = true;
			}
		}
    if(!insideCurve) actualU = UCurve_[nc];
    Info << "alphaMixed --> Flow" << actualFlow << " and U " << actualU << endl;

    //gradient relaxation

    scalarField alphap =
        patch().lookupPatchField<volScalarField, scalar>(alphaName_);

    alphap = max(alphap, scalar(0));
    alphap = min(alphap, scalar(1));

    scalarField ureduction = 0.9*alphap + scalar(0.1);

    this->refValue() = vectorField(patch().size(),actualU*UDir_)*ureduction;

    this->valueFraction() = maxVFraction_*ureduction;
    mixedFvPatchField<vector>::updateCoeffs();
```
Then you should good to test the case again. The results should be different now. The velocity of the air phase near the water is more softly attached to that velocity.

<img src=https://github.com/Leomm97/OpenFOAM-Programming/blob/f6ca1f2a61d0322814e63d4f9b56fae6b46d6cc4/images/weirAlphaMixed2.png alt="Gradient-relaxation" width="800" />

This is the end!