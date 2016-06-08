**_Welcome to the hscSphinx-MSSG version wiki!_**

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

## Now we go to the Pipeline html doc 
(This is the one i've forked and proc'd through sphinx, and am currently editing the Wiki of) 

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

`  py ../obs_subaru/bin/registryInfo.py DATA/registry.sqlite3
`

### Single Frame Processing

### Coadd Processing

###
###
###
###



