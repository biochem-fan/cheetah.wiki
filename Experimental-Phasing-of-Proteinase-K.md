# Experimental Phasing of Proteinase K

In this section, we reprocess a subset of images from Proteinase K Praseodymium phasing dataset.
This study was published by Sugahara et al as "[Hydroxyethyl cellulose matrix applied to serial crystallography](http://dx.doi.org/10.1038/s41598-017-00761-0)" in Scientific reports (2017). Hit images from Cheetah pipeline have been uploaded to [CXIDB entry 48](http://www.cxidb.org/id-48.html).

## Dataset preparation

To save processing time, we use only runs 359465 to 359472. Since each run was split into three blocks, we have 24 files in total, which amount to about 23 GB. Please download them from CXIDB. If you have access to SACLA HPC, images are also available at `/lfs01/2018A/8023/public/CXIDB-48-ProK-Pr/`.

To mimic the real world situation, we do not use the refined geometry but start from scratch using the initial geometry. Download `cxidb_48_metadata.tar.gz` and take `sacla-15oct-10keV-orig.geom`. As discussed in the `README` file, `adu_per_eV` lines have errors. Change `q1/adu_per_eV = 0.000` to `q1/adu_per_eV = 0.001`. Repeat the same for `q2/adu_per_eV`, `q3/adu_per_eV`, ..., up to `q8/adu_per_eV`. We called this file `orig.geom`.

## Processing with CrystFEL 0.6.3

