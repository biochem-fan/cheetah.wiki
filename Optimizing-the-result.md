## Optimization of detector metrology

You can use `geoptimiser` in the CrystFEL suite:

    geoptimiser -i indexed.stream -g original.geom -o optimized.geom -e -c connected -q independent

While several hundred images are sufficient for optimizations of the detector distance and 
spot finding parameters, you should use as many images as possible for `geoptimiser`.

**TODO** write more