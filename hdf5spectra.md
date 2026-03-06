# Design documentation for the structure of Spectrum files in hd5 5.  See Issue #232

Several spectra can be written to one hdf5 file (swrite -format hdf5 fname spec1 spec2...

## Initial Structure:

```
root
   \ Spectrum group1 (name is spectrum name).
    \  "contents" data set has the data from the spectrum.
    
```

As we flesh out how to stor parameters, metadata and so on, there will be more stuff added to the above.
The spectrum contents will need to have attributes so that we know how to restore it.  Note that the dimensionality and the dimensions can be gotten directly from the data set.  What I don't see or isn't in the scope of hdf5:

*  The data type of the spectrum.
*  The spectrum type.
*  X parameter ids  (array)
*  Y parameters ids (array).
*  Xaxis limits
*  YAxis limits

These can be attributes of the contents data-set.
