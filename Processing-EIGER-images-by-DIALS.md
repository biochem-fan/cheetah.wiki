# Processing EIGER images by DIALS

This has nothing to do with SACLA but may be useful for serial crystallography at synchrotrons.

We use `dials.stills_process` to process still images. However, before starting batch processing, we first do it manually to find parameters.

## Importing images

As with rotation dataset, we use `dials.import`. You can override wrong information in the master h5 as follows.

```sh
dials.import stills_master.h5 geometry.beam.wavelength=1.00 \
   panel.origin=-33.73,-39.96,-78 panel.fast_axis=1,0,0 panel.slow_axis=0,1,0
```

If you have a CrystFEL geometry file, you can calculate the panel origin by multiplying `corner_x` and `corner_y` by the pixel size (the inverse of `res`). For example, in the case above, the relevant sections in the geometry file are:

```
res        = 13333.3
0/corner_x = -449.692089
0/corner_y = -532.831936
```

You can also use the circle fitting feature in iMOSFLM to find the beam center. Note that you have to swap X and Y from iMOSFLM.

## Generating the pixel mask

DIALS respects the pixel mask in the master h5. If you want to add more masks (i.e. beam stop, rings, etc), you can use `dials.generate_mask`.

```sh
dials.generate_mask datablock.json resolution_range=2.85,2.91 resolution_range=2.45,2.5 \
   untrusted.rectangle=448,462,255,516
```

This creates `mask.pickle`. Repeat `dials.import` with `mask=mask.pickle`.

```sh
dials.import stills_master.h5 geometry.beam.wavelength=1.00 \
   panel.origin=-33.73,-39.96,-78 panel.fast_axis=1,0,0 panel.slow_axis=0,1,0 \
   mask=mask.pickle
```

**TODO**: Make sure that the internal mask is also applied.

## Spot finding

```sh
dials.find_spots datablock.json mask=mask.pickle
```
(I don't know why the mask specified in datablock.json is ignored; probably a bug)

Check spot finding results:

```sh
dials.image_viewer datablock.json strong.pickle
```
When the result is not satisfactory, we typically tweak `gain`, `min_spot_size` and `global_threshold`.

## Indexing

```sh
dials.index datablock.json strong.pickle space_group=P43212  unit_cell=79.4,79.4,37.8 \
 d_min_start=2.5 indexing.method=real_space_grid_search ewald_proximal_volume_max=0.05 \
 scan_range=1,2
```

We put `scan_range=1,2` to index only the first image in the container. I don't know why we sometime need to increase `ewald_proximal_volume_max`.

## Batch processing

**TODO**: Write!