We strongly recommend you to

1. optimize the camera length
2. optimize spot finding parameters in CrystFEL
3. refine the detector metrology 

to get the most of your dataset. 

## Optimization of the camera length

The camera length (detector distance) is nominally 50.0 mm at the
experimental hutch 4 but can vary more than 2 mm.
You can try various camera lengths by changing 'clen' line in 
the geometry file. We typically try 49.5 mm to 52.5 mm by 0.5 mm.

First, make a clen-test directory and go to it.

```bash
mkdir clen-test
cd clen-test
```

Let's work on run266719-1. It contains about 1200 hits, which are more than enough. (Actually, 300 hits are enough). Create a file list for CrystFEL.

```bash
ls ../266719-1/run266719-1.h5 > 266719-1.lst
```

Use the following one-liner to create many geometry files with varying camera lengths.

```bash
ln -s ../266711-0/266711.geom sacla-15jan.geom # all geometries are the same
for len in `seq 495 5 520`; do sed 's/clen.*/clen = 0.0'$len'/' sacla-15jan.geom > sacla-15jan-$len.geom; done
```

Make a CrystFEL cell file "lysozyme.cell". The values came from the first indexing results from the pipeline.

```
CrystFEL unit cell file version 1.0

lattice_type = tetragonal
centering = P
unique_axis = c 

a = 80.65 A
b = 80.65 A
c = 39.20 A

al = 90.0 deg
be = 90.0 deg
ga = 90.0 deg
```

Submit indexing jobs. Make index-dirax-clen.sh as follows,

```bash
#!/bin/bash
#PBS -o index-dirax-$TARGET-$CLEN.stdout
#PBS -e index-dirax-$TARGET-$CLEN.stderr
#PBS -l nodes=1:ppn=12
#PBS -q serial

source ~sacla_sfx_app/setup.sh

if [ -z "$TARGET" -o -z "$CLEN" ]; then
        echo "please set TARGET and CLEN"
        exit 1
fi

indexamajig -i $TARGET.lst -o dirax-$TARGET-$CLEN.stream -j 12 -g sacla-15jan-$CLEN.geom -p ../lysozyme.cell \
 --indexing=dirax --peaks=zaef --threshold=400 --min-gradient=40000 --min-snr=5 --int-radius=3,4,7
```

and submit jobs:

```bash
for len in `seq 495 5 520`; do qsub -d . index-dirax-clen.sh -v TARGET=266719-1,CLEN=$len; done
```

If you are working not on SACLA HPC, but locally, try the following (slower):

```bash
for len in `seq 495 5 520`; do TARGET=266719-1 CLEN=$len bash index-dirax-clen.sh; done
```

Examine the indexing rate. The `index_rate` command is a bash function defined as follows.

```bash
index_rate() { for f in "$@";  do echo -n $f; awk '/Ev/ {ev +=1} /Cell/ {cell += 1} END{print " ", ev, cell, cell     * 100/ev}' $f; done }
```

The result is a table. The columns are filename, the number of the images, the number of the indexed images and the indexing rate.

```
$ index_rate *.stream
dirax-266719-1-495.stream  1222 134 10.9656
dirax-266719-1-500.stream  1222 672 54.9918
dirax-266719-1-505.stream  1222 750 61.3748
dirax-266719-1-510.stream  1222 751 61.4566
dirax-266719-1-515.stream  1222 744 60.8838
dirax-266719-1-520.stream  1222 724 59.2471
```

Clearly, the distance 50.5 mm or 51.0 mm look promising. Examine the distribution of
cell parameters by `cell_explorer`.

Take the camera length that gave the highest number of indexed images. However, if the distribution is 
skewed, you should use the value that gave the most symmetrical and sharp distribution.

In this case, the distribution for 51.0 mm has tails to the right and higher SD than the distribution for 50.5 mm.
Thus, we use 50.5 mm. 

**TODO** Add screen shots

If you look carefully, you might notice that the distribution for 50.5 mm are slightly skewed to the left.
Probably the best value is in between, say, 50.6 or 50.7 mm. If you have time, try these numbers!

Now that we know more accurate cell parameters (remember that they are highly correlated with the detector
distance), we can update the cell file. Run `othercell` again to get the cell parameters consistent
with the tetragonal lattice.

```
$ othercell
Type cell >>
78.91 78.92 37.88 90.02 90.03 90.01
Type lattice type >>
P
Type target cell, or eof (control/D) for no target >>

<<<<<<<<<<<

Input  cell: 
78.910078.920037.8800   90.020090.030090.0100
 - Lattice Type P
Lattice point group: P 4 2 2
 within angular tolerance    3.0 (reset with eg -tol[erance] 5)

                      Lattice cell:   78.92  78.92  37.88     90.00  90.00  90.00
Lattice unit cell after reindexing:   78.91  78.92  37.88     90.02  90.03  90.01
```

Let's save the result to `lysozyme-opt.cell`:
```
CrystFEL unit cell file version 1.0

lattice_type = tetragonal
centering = P
unique_axis = c 

a = 78.92 A
b = 78.92 A
c = 37.88 A

al = 90.0 deg
be = 90.0 deg
ga = 90.0 deg
```

## Optimization of the beam center

Next, we optimize the beam center by `detector_shift` script in the CrystFEL suite.
The first argument to the script is the stream file and the second is the geometry file.

```bash
$ cctbx.python ~sacla_sfx_app/packages/crystfel-0.6.2/scripts/detector-shift dirax-266719-1-505.stream sacla-15jan-505.geom
Mean shifts: dx = 0.03 mm,  dy = 0.03 mm
Applying corrections to sacla-15jan-505.geom, output filename sacla-15jan-505-predrefine.geom
default res 20000.000000
```

This time, the error was not so big; the pixel size of the MPCCD is 0.050 mm = 50 um.

We will use `sacla-15jan-505-predrefine.geom` in the next steps.

**TODO** Add figure

## Optimization of spot finding parameters

You can change --min-gradient, --threshold and --min-snr arguments for indexamajig. 
We do not use spot lists from Cheetah for indexing.

It suffices to test parameters on a subset of images (say, 300).

TODO: Add an example

## Optimization of detector metrology

You can use geoptimiser in the CrystFEL suite:

    geoptimiser -i indexed.stream -g original.geom -o optimized.geom -e -c connected -q independent

TODO: write more