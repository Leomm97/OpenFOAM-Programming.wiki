This patch boundary condition is programmed in OpenFOAM 8 of the OpenFOAM foundation (openfoam.org).

# Exploring existing bondary conditions
Many of the boundary conditions are derived types. The most basic are: fixedValue, fixedGradient and mixed
```bash
ls $FOAM_SRC/finiteVolume/fields/fvPatchFields/basic
```
With 'grep' we will explore them in OpenFOAM source code
```bash
grep -rl “fixedValue" $FOAM_SRC/finiteVolume/fields/fvPatchFields/derived
<u>Underline this text</u>

```
# Copying an existing boundary condition to a alphaMixedVelocity
<u>Underline this text</u>


```bash
cp -r $FOAM_SRC/finiteVolume/fields/fvPatchFields/derived/variableHeightFlowRateInletVelocity alphaMixedVelocity
mkdir alphaMixedVelocity/Make
cd alphaMixedVelocity;
```
Other code

```markdown
<pre style="color: red;">
sudo apt-get install git
</pre>