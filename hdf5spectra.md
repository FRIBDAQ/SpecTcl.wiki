# Design documentation for the structure of Spectrum files in hd5 5.  See Issue #232

Several spectra can be written to one hdf5 file (swrite -format hdf5 fname spec1 spec2...

## Initial Structure:

```
root
   \ Spectrum group1 (name is spectrum name).
     +  Attribute - spectrum type
     +  Attribute - data type.
    \  "contents" data set has the data from the spectrum.
      + Xaxis attribute (low, high bins).
      + Yaxis attribute (low, hig bins) ... if 2d underlying storage.
      + Gate-name attribute - name of gate set on spectrum.
    \ "xparameters" data set - vector of parameter names for x axis.
    \ "yparameters"  data set - vector of parameter names for y axis.
    \ "metadata" data set - vector<string,string> (name value pairs).
      this is written as an [n][2] array where 0 is the name, and 1 the value of metadata[i].
   
```

As we flesh out how to stor parameters, metadata and so on, there will be more stuff added to the above.
The spectrum contents will need to have attributes so that we know how to restore it.  Note that the dimensionality and the dimensions can be gotten directly from the data set.  What I don't see or isn't in the scope of hdf5:

