Welcome to the hscSphinx-MSSG version wiki!

## Making ci_hsc work

### This assumes all the LSST stack and then ci_hsc are properly installed 
(see Hipchat discussion for all of this)

From here, I modified the `Sconstruct` file in the dir to run over only one i-band and one r-band chip to minimize proc time, then ran scons in the dir.

This did all the proc, writing files out into various dirs under the DATA subdir.

### Now we go to the Pipeline html doc 
(This is the one i've forked and proc'd through sphinx, and am currently editing the Wiki of) 