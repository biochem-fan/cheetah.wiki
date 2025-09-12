# CrystFEL 0.12

This is not part of the tutorial; this is my notes on installation and results of initial evaluation.

## Installation

Installation was performed in the same way as [[CrystFEL-0.11#crystfel-011-1]].

## Testing

### Can we refine the detector distance?

Let's repeat the test in [[CrystFEL-0.11#can-we-refine-the-detector-distance]].

The index rate:

```
$ index_rate *.stream
xg-198167-1-492.stream  476 269 56.5126
xg-198167-1-496.stream  476 375 78.7815
xg-198167-1-500.stream  476 394 82.7731
xg-198167-1-504.stream  476 387 81.3025
xg-198167-1-508.stream  476 367 77.1008
xg-198167-1-512.stream  476 149 31.3025
```

Unit cell parameters:

```bash
$ for f in *.stream; do echo -n $f" "; sh ~/scripts/cell.sh $f; done
xg-198167-1-492.stream  77.99  77.99  37.34  90.00  90.00  90.00 sigma   0.29   0.29   0.32   0.00   0.00   0.00
xg-198167-1-496.stream  78.50  78.50  37.61  90.00  90.00  90.00 sigma   0.32   0.32   0.34   0.00   0.00   0.00
xg-198167-1-500.stream  79.05  79.05  37.89  90.00  90.00  90.00 sigma   0.33   0.33   0.36   0.00   0.00   0.00
xg-198167-1-504.stream  79.61  79.61  38.18  90.00  90.00  90.00 sigma   0.34   0.34   0.36   0.00   0.00   0.00
xg-198167-1-508.stream  80.12  80.12  38.46  90.00  90.00  90.00 sigma   0.34   0.34   0.38   0.00   0.00   0.00
xg-198167-1-512.stream  80.59  80.59  38.70  90.00  90.00  90.00 sigma   0.34   0.34   0.39   0.00   0.00   0.00
```

Now that Bravais lattice constraints are applied, we cannot use the mismatch between a and b and between angles and 90 as selection criteria. Or we can use a P1 cell file.

We cannot use `detector-shift` to quickly adjust the beam center.

Let's try the new `show-residual` command:

```bash
$ for z in `seq 492 4 512`; do echo ==DISTANCE $z mm ==; ~/packages/crystfel-0.12.0/build/show_residuals -g sacla-24feb-shimada-$z.geom mille-xg-198167-1-$z/mille-data.bin 2>&1 | grep "Group all" -A3; done
==DISTANCE 492 mm ==
Group all:
   Mean spot deviation in x-direction (5271 measurements) = +34.853792 µm
   Mean spot deviation in y-direction (5271 measurements) = +38.676323 µm
   Mean absolute reflection excitation error (5271 measurements) = +0.008141 nm^-1
==DISTANCE 496 mm ==
Group all:
   Mean spot deviation in x-direction (7317 measurements) = +36.235735 µm
   Mean spot deviation in y-direction (7317 measurements) = +39.397538 µm
   Mean absolute reflection excitation error (7317 measurements) = +0.005599 nm^-1
==DISTANCE 500 mm ==
Group all:
   Mean spot deviation in x-direction (7792 measurements) = +38.074937 µm
   Mean spot deviation in y-direction (7792 measurements) = +38.721158 µm
   Mean absolute reflection excitation error (7792 measurements) = +0.004037 nm^-1
==DISTANCE 504 mm ==
Group all:
   Mean spot deviation in x-direction (7918 measurements) = +38.375901 µm
   Mean spot deviation in y-direction (7918 measurements) = +37.628737 µm
   Mean absolute reflection excitation error (7918 measurements) = +0.004266 nm^-1
==DISTANCE 508 mm ==
Group all:
   Mean spot deviation in x-direction (7907 measurements) = +39.560330 µm
   Mean spot deviation in y-direction (7907 measurements) = +38.403526 µm
   Mean absolute reflection excitation error (7907 measurements) = +0.005872 nm^-1
==DISTANCE 512 mm ==
Group all:
   Mean spot deviation in x-direction (3190 measurements) = +39.639796 µm
   Mean spot deviation in y-direction (3190 measurements) = +35.278825 µm
   Mean absolute reflection excitation error (3190 measurements) = +0.007525 nm^-1
```

Again, the RMSD is not very useful, but the number of "measurements" seems highest at the right distance.

Let's refine at the `-l0 --camera-length` level.

```bash
for z in `seq 492 4 512`; do
    ~/packages/crystfel-0.12.0/build/align_detector -g sacla-24feb-shimada-$z.geom \
    -o sacla-24feb-shimada-$z-mille.geom mille-xg-198167-1-$z/mille-data.bin \
    -l0 --camera-length --panel-totals 2>&1 > sacla-24feb-shimada-$z-mille.log
done
```

The result:

```bash
$ grep q1/coffset *mille.geom # z + coffset added manually
sacla-24feb-shimada-492-mille.geom:q1/coffset = 0.000881  # 50.081 mm
sacla-24feb-shimada-496-mille.geom:q1/coffset = 0.000544  # 50.144 mm
sacla-24feb-shimada-500-mille.geom:q1/coffset = 0.000191  # 50.191 mm
sacla-24feb-shimada-504-mille.geom:q1/coffset = -0.000188 # 50.212 mm
sacla-24feb-shimada-508-mille.geom:q1/coffset = -0.000553 # 50.247 mm
sacla-24feb-shimada-512-mille.geom:q1/coffset = -0.000909 # 50.291 mm
```

This suggests that the true value is around 50.2 mm.
The initial value dependency is weaker than CrystFEL 0.11, which is a good news.

Let's examine the beam center.

```bash
$ grep q1 sacla-24feb-shimada-*-mille.log # The unit is mm.
sacla-24feb-shimada-492-mille.log:      q1:    0.044    0.048    0.881        0.000°    0.000°    0.000°
sacla-24feb-shimada-496-mille.log:      q1:    0.045    0.048    0.544        0.000°    0.000°    0.000°
sacla-24feb-shimada-500-mille.log:      q1:    0.047    0.048    0.191        0.000°    0.000°    0.000°
sacla-24feb-shimada-504-mille.log:      q1:    0.048    0.047   -0.188        0.000°    0.000°    0.000°
sacla-24feb-shimada-508-mille.log:      q1:    0.049    0.048   -0.553        0.000°    0.000°    0.000°
sacla-24feb-shimada-512-mille.log:      q1:    0.051    0.047   -0.909        0.000°    0.000°    0.000°
```

The shift seems consistent across all Z.

`q2/corner` changed from (36.444, 497.856) to (37.395, 498.794) px. When this dataset was initially processed with CrystFEL 0.10.2, `detector-shift` moved it to (36.709, 498.136) px.