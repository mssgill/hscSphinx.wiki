**_Welcome to the hscSphinx-MSSG version wiki!_**

Accompanying GDoc: https://docs.google.com/document/d/1nVYmvO9RbKxWBTg8ZbkIS5TkxKCIZ5D9dyJ8vC5duN4/edit#

# Making ci_hsc work

## This assumes all the LSST stack and then ci_hsc are properly installed 
(see Hipchat discussion for all of this)

From here, I modified the `Sconstruct` file in the dir to run over only one i-band and one r-band chip to minimize proc time, then ran scons in the dir.

This did all the proc, writing files out into various dirs under the DATA subdir.  I also redirected the output to `run.screenoutput.txt` so I could see the cmds that are being run.

They are, in order:

- ingestImages.py
- processCcd.py
- makeCoaddTempExp.py
- assembleCoadd.py
- processCcd.py

## Now we go to the Pipeline wiki html doc 
(i.e. This one that is in a fork of the hscSphinx repo, was proc'd through sphinx)

### Background Information

The --id flag takes some of the following:

- visit=xxxx  --> this one is unique
- ccd=0 to 111
- field=descriptor
- filter=HSC-I e.g.
- dateObs=2016-06-07
- tract=x
- patch=x,x

Also: use ".." for range, and "x^y" for specific vals x and y only.
 
### The Data Repository

From ci_hsc dir this works to see what files i've proc'd:

    py ../obs_subaru/bin/registryInfo.py DATA/registry.sqlite3


##### General info

    hscProcessCcd.py --> processCcd.py 

for the ci_hsc repo

##### Making detrends

These cmds don't seem to exist in the ci_hsc repo  (`reduceFlat.py, reduceBias.py` etc.)

### Single Frame Processing

Needed to update some pkgs, so I did a git pull in the lsstsw folder.  (see Hipchat discussion of 6/14-15/2016).

Then this worked:

     processCcd.py DATA --output /Users/m/fizzAndAstro/lsst/lsstsw/ci_hsc/DATA

On my system, this processed 17M of FITS files into ~6G of output proc'd files underneath this dir:

    ci_hsc/DATA/00671

### Coadd Processing 

As part of trying to get the skyMap to show up, this cmd will execute:

    py showVisitSkyMap.py DATA 0 903986 --showPatch

partway, then lock up.

This cmd:

    makeDiscreteSkyMap.py   . --output /Users/m/fizzAndAstro/lsst/lsstsw/ci_hsc/DATA/

has a conflict with a previous data dir already being there  (see Hipchat, 6/22/2016).


....

###
###
###
###



