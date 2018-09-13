# Serial Femtosecond Crystallography at SACLA

This wiki provides useful information for serial femtosecond crystallography (SFX) experiments at SACLA.
Please note that this is an **unofficial** documentation; the author is a power user of SACLA but _not_
a member of the facility.

In case of trouble, please contact me by mail or through the "Issues" page.

Currently (May, 2018), this tutorial and the pipeline use CrystFEL 0.6.3. Some command-line options have changed in CrystFEL 0.7.0. The documentation and installation at SACLA will be updated after testing.

**NOTE:** Since September 2018, we can no longer access old per-shot metadata in the database (SyncDAQ DB). This means that per-shot wavelengths of the test dataset used in this tutorial are unavailable. The pipeline will use the configured wavelength (7 keV) instead of actual measured values. The output of each step will be different from the text and the final data quality will be lower.

## References

First of all, we recommend **all** users to read the following documentations.
* [CrystFEL website](http://www.desy.de/~twhite/crystfel/), especially tutorials and best practices.
* [Data processing pipeline for serial femtosecond crystallography at SACLA](http://scripts.iucr.org/cgi-bin/paper?zw5001)  
  Nakane et al. _J. Appl. Crystallogr._ 49.3 (2016), open access

## Contents

* Basics
   * [[Running the pipeline]]
   * [[Running CrystFEL]]
   * [[Optimizing the result]]
   * [[SACLA HPC system]]
   * [[Online (realtime) analysis]]
   * [[Working with MPCCD images]]

* Advanced topics
   * [[Experimental phasing]]
   * [[Time resolved experiments (without timing tool)]]
   * [[Time resolved experiments (with timing tool)]]
   * [[Dealing with unusual geometry and mask]]
   * [[Processing MPCCD images by DIALS]]
   * [[Processing MPCCD images by cppxfel]] (needs developer version)

* Serial crystallography at synchrotrons
   * [[Processing EIGER images in CrystFEL]]
   * [[Processing EIGER images by DIALS]]

* Processing Examples
   * [[Experimental Phasing of Proteinase K]]