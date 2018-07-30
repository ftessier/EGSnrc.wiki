Custom materials can be added by creating your own density correction files. This is done using the ESTAR program provided by NIST, though currently some manual steps are required to adjust the format to be compatible with EGSnrc.

1. Go to the [ESTAR](https://physics.nist.gov/PhysRefData/Star/Text/ESTAR.html) web application.

2. Click on `unique material` to specify a compound or mixture.

3. Enter a `Material Name`, `density` and the formulae and relative weights. Click `Submit`.

4. In order to use the same energy grid for the data as in EGSnrc, create a new text file. Copy/paste the data below into a text file. On the ESTAR page, click on the \,\Verb|Choose File|\, button under \,\Verb|Additional Energies|\, and select the file.

```
1.00E-03
1.25E-03
1.50E-03
1.75E-03
2.00E-03
2.50E-03
3.00E-03
3.50E-03
4.00E-03
4.50E-03
5.00E-03
5.50E-03
6.00E-03
7.00E-03
8.00E-03
9.00E-03
1.00E-02
1.25E-02
1.50E-02
1.75E-02
2.00E-02
2.50E-02
3.00E-02
3.50E-02
4.00E-02
4.50E-02
5.00E-02
5.50E-02
6.00E-02
7.00E-02
8.00E-02
9.00E-02
1.00E-01
1.25E-01
1.50E-01
1.75E-01
2.00E-01
2.50E-01
3.00E-01
3.50E-01
4.00E-01
4.50E-01
5.00E-01
5.50E-01
6.00E-01
7.00E-01
8.00E-01
9.00E-01
1.00E+00
1.25E+00
1.50E+00
1.75E+00
2.00E+00
2.50E+00
3.00E+00
3.50E+00
4.00E+00
4.50E+00
5.00E+00
5.50E+00
6.00E+00
7.00E+00
8.00E+00
9.00E+00
1.00E+01
1.25E+01
1.50E+01
1.75E+01
2.00E+01
2.50E+01
3.00E+01
3.50E+01
4.00E+01
4.50E+01
5.00E+01
5.50E+01
6.00E+01
7.00E+01
8.00E+01
9.00E+01
1.00E+02
1.25E+02
1.50E+02
1.75E+02
2.00E+02
2.50E+02
3.00E+02
3.50E+02
4.00E+02
4.50E+02
5.00E+02
5.50E+02
6.00E+02
7.00E+02
8.00E+02
9.00E+02
1.00E+03
1.25E+03
1.50E+03
1.75E+03
2.00E+03
2.50E+03
3.00E+03
3.50E+03
4.00E+03
4.50E+03
5.00E+03
5.50E+03
6.00E+03
7.00E+03
8.00E+03
9.00E+03
1.00E+04
```

5. Uncheck the `Include default energies` checkbox. Now, click `Submit`.

6. In the data table that is generated, check the column titled `Density Effect Parameter`. The click `Download data`.

7. This data is the foundation of your new density correction file for EGSnrc. However, it is necessary to adjust the header to a format that EGSnrc is familiar with. Note the mean ionization energy `I` and density, but then remove the header text from the file. Replace it with the EGSnrc format, above the two columns of data:

```
line 1: materialName
line 2: numberOfEnergies meanIonizationEnergy density numberOfElements
line 3: for each element: atomicNumber massFraction
remaining lines: data from ESTAR
```

The `materialName` is any name of your choosing. The `numberOfEnergies` is the number of energies that you saved into the file in step 4, which should be `113`. The `meanIonizationEnergy` was output by ESTAR, and the density you input. The `numberOfElements` is the number different elements that you will be listing the mass fractions for, in the list of `atomicNumber` and `massFraction`. Example for water:

```
  water_ liquid
         113   75.000000       1.0000000               2
  1 0.111894  8 0.888106
...etc...
```
