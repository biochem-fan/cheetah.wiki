## Introduction

Now that hit images have been written out in the HDF5 format by Cheetah,
we are ready to index and integrate them CrystFEL. 

Why do we run CrystFEL again while the pipeline did it automatically?
It is to use better parameters. Parameters that affects the data quality
include:

-   cell parameters
-   detector distance (camera length)
-   beam center
-   spot finding parameters
-   detector metrology (arrangement of eight sensor panels in MPCCD)

Before data processing, you know only rough estimates of them.
The pipeline processes the dataset with default parameters to give you 
a bottom line result. You should optimize the parameters by trial-and-error.
Some of them, such as the detector distance, beam center and detector metrology,
are relatively stable during a beam time. Thus, if you have collected a calibration 
datasets at the beginning of the beam time, you can refine them just once and
apply it to other datasets. Cell parameters and spot finding parameters should be
optimized for every sample.

The first CrystFEL run was performed without providing the known cell parameters.
Recall that the distributions of cell parameters were not very sharp and contained 
lots of outliers (misindexed images).

![Screen shot of cell_explorer](images/Cell-explorer.png)

By running CrystFEL again with cell parameters, we can reject outliers (study the 
`--tolerance` option of `indexamajig`).

We will proceed as follows:

1.   optimize the camera length (omittable if known)
2.   optimize the beam center (omittable if known)
3.   optimize spot finding parameters
4.   index all images
5.   refine detector metrology ((Optimizing the result))

## Preparing for processing

You are not allowed to run resource intensive programs (`indexamajig`, `process_hkl`, etc) on fep. 
If you run `indexamajig` on fep, your connection will be closed.

Run `qsub` on fep to submit an interactive job. The worker node has 12 cores and 24 GB RAM.

```bash
qsub -I -v DISPLAY -l nodes=1:ppn=12
```

The `-v DISPLAY` option enables you to use GUI applications (like `cell_explorer`).

You cannot submit a job by `qsub` from an interactive job. To run `qsub`, you have
to go back to fep (or hpc01-smp03 on site), or ssh to fep:

```bash
ssh fep qsub -d `pwd` job.sh # ... other options
```

You can also use hcp01-smp03 on site. See [[SACLA HPC system]] for details.

## Optimization of the camera length

The camera length (detector distance) is nominally 50.0 mm at the
experimental hutch 4 but can vary more than 2 mm.
You can try various camera lengths by changing 'clen' line in 
the geometry file. We typically try 49.5 mm to 52.5 mm by 0.5 mm.

First, make the `clen-test` directory and go to it.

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

The distributions for 50.5 mm:
![Screen shot of cell_explorer for 50.5 mm](images/Cell-explorer-505.png)

The distributions for 51.0 mm:
![Screen shot of cell_explorer for 51.0 mm](images/Cell-explorer-510.png)

In this case, the distributions for 51.0 mm have tails to the right and higher SD than the 
distributions for 50.5 mm. Thus, we use 50.5 mm. 

If you look carefully, you might notice that the distributions for 50.5 mm are slightly skewed to the left.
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
![Screen shot of detector_shift for 51.0 mm](images/Detector-shift.png)

This time, the error was not so big; the pixel size of the MPCCD is 0.050 mm = 50 um.

We will use `sacla-15jan-505-predrefine.geom` in the next steps.

## Optimization of spot finding parameters

You can change `--min-gradient`, `--threshold` and `--min-snr` arguments for `indexamajig`. 
We use the built-in spot finder in CrystFEL (Zaefferer algorithm) and do not use spot lists 
from Cheetah for indexing.

Let's work under the `zaef-test` directory. Copy the file list and the updated geometry file.

```bash
mkdir zaef-test
cd zaef-test
cp ../clen-test/266719-1.lst .
cp ../clen-test/sacla-15jan-505-predrefine.geom .
```

We use the following job script called `index-dirax-zaef.sh`.

```bash
#!/bin/bash
#PBS -o index-dirax-$TARGET-th$THRESH-gr$GRAD.stdout
#PBS -e index-dirax-$TARGETth$THRESH-gr$GRAD.stderr
#PBS -l nodes=1:ppn=12
#PBS -q serial

source ~sacla_sfx_app/setup.sh

if [ -z "$TARGET" -o -z "$THRESH" -o -z "$GRAD" -o -z "$SNR" ]; then
        echo "please set TARGET, THRESH and GRAD"
        exit 1
fi

indexamajig -i $TARGET.lst -o dirax-$TARGET-th$THRESH-gr$GRAD-snr$SNR.stream -j 12 \
 -g sacla-15jan-505-predrefine.geom -p ../lysozyme-opt.cell --indexing=dirax \
 --peaks=zaef --threshold=$THRESH --min-gradient=$GRAD --min-snr=$SNR --int-radius=3,4,7
```

Try several combinations of parameters. We typically use `threshold` 400, `min-snr` 5 and vary `min-gradient`.

```bash
qsub -d . index-dirax-zaef.sh -v TARGET=266719-1,SNR=5,THRESH=400,GRAD=10000
qsub -d . index-dirax-zaef.sh -v TARGET=266719-1,SNR=5,THRESH=400,GRAD=25000
qsub -d . index-dirax-zaef.sh -v TARGET=266719-1,SNR=5,THRESH=400,GRAD=50000
qsub -d . index-dirax-zaef.sh -v TARGET=266719-1,SNR=5,THRESH=400,GRAD=100000
qsub -d . index-dirax-zaef.sh -v TARGET=266719-1,SNR=5,THRESH=400,GRAD=200000
# If you are not using the job system, the syntax will be:
#  TARGET=266719-1 SNR=5 THRESH=400 GRAD=50000 bash index-dirax-zaef.sh
```

Check the results:

```
$ index_rate *.stream
dirax-266719-1-th400-gr1000000-snr3.stream  1222 700 57.2831
dirax-266719-1-th400-gr100000-snr3.stream  1222 781 63.9116
dirax-266719-1-th400-gr10000-snr3.stream  1222 760 62.1931
dirax-266719-1-th400-gr1000000-snr5.stream  1222 702 57.4468
dirax-266719-1-th400-gr200000-snr5.stream  1222 763 62.4386
dirax-266719-1-th400-gr100000-snr5.stream  1222 766 62.6841
dirax-266719-1-th400-gr50000-snr5.stream  1222 759 62.1113
dirax-266719-1-th400-gr25000-snr5.stream  1222 749 61.293
dirax-266719-1-th400-gr10000-snr5.stream  1222 751 61.4566
```

Let's use `threshold` 400, `min-snr` 3 and `min-gradient` 100000.
If you have time, you can try more. 

NOTE: `--min-snr` for `indexamajig` has nothing to do with `--min-snr` in
`process_hkl` and `check_hkl`. The former deals with spot finding while
the latter deals with rejection during merging. **NEVER** use the latter, as
it significantly biases the result and leads to falsely good data statistics.

## Re-processing of all images

OK, let's re-process all images using the optimized parameters.
Create an `indexing` directory and create the list of image files.

```bash
mkdir indexing
cd indexing
ln -s ../sacla-15jan-505-predrefine.geom
ls ../{266711..266721}-?/run*.h5 |sort|tee 266711-266721.lst
```

We can process the images by the following command,

```bash
# NEVER run this on fep!
indexamajig -i 266711-266721.lst -o 266711-266721-dirax.stream -j 12 \
 -g sacla-15jan-505-predrefine.geom \
 -p ../lysozyme-opt.cell --indexing=dirax \
 --peaks=zaef --threshold=400 --min-gradient=100000 --min-snr=5 --int-radius=3,4,7
```

but we can speed up by using one node for each HDF5 file.
Make a job submission script named `run-index-cmd.sh`:

```bash
#!/bin/bash
#PBS -o index-$TARGET-$METHOD.stdout
#PBS -e index-$TARGET-$METHOD.stderr
#PBS -l nodes=1:ppn=12
#PBS -q serial

source ~sacla_sfx_app/setup.sh

if [ $# -eq 2 ]; then
        TARGET=$1
        METHOD=$2
fi

if [ -z "$TARGET" -o -z "$METHOD" ]; then
	echo "Option: TARGET.h5 METHOD "
	exit 1
fi

OUTPUT=`basename $TARGET`
OUTPUT=${OUTPUT%.h5}

indexamajig -i - -o $OUTPUT-$METHOD.stream -j 12 -g sacla-15jan-505-predrefine.geom \
 -p ../lysozyme-opt.cell --indexing=$METHOD \
 --peaks=zaef --threshold=400 --min-gradient=100000 --min-snr=5 --int-radius=3,4,7 <<EOF
$TARGET
EOF
```

and submit jobs using [GNU parallel](http://www.gnu.org/software/parallel/).

```bash
parallel qsub -d . run-index-cmd.sh -v TARGET={},METHOD=dirax < $TARGET

# This is equivalent to:
#  while read f; do qsub -d . run-index-cmd.sh -v TARGET=$f,METHOD=dirax; done < 266711-266721.lst
```

This creates multiple stream files. Concatenate them (this is not necessary for `partialator`).
You may delete temporary files.

```bash
cat run{266711..266721}-?-dirax.stream > 266711-266721-dirax.stream
rm -f run{266711..266721}-?-dirax.stream # or move to somewhere
rm -fr indexamajig.* # do not do this on fep, otherwise you will be kicked out
```

Count the numbers of hits and indexed images.
You can use `index_rate` defined above but `grep -c` is significantly faster
for a large stream file.

```bash
$ grep -c Cell 266711-266721-dirax.stream # indexed
22298
$ grep -c Event 266711-266721-dirax.stream # hits
34250
```

The index rate was 65 %.

