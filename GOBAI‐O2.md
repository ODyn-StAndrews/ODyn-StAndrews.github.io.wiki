### GOBAI-O2
[Homepage](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.nodc:0259304)  
Associated paper: [Sharp et al. (2022)](https://essd.copernicus.org/preprints/essd-2022-308/)  
Download location: [NCEI](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.nodc:0259304)  

**Download procedure**
* HTTPS and FTP options are available, as detailed at the NCEI download location.
* `wget` command for downloading all relevant data (and complementary info) at the HTTPS site:
    *  `wget -A nc,jpg,xml,txt,png --cut-dirs=4 -r -c -nH -nd -np --content-disposition "https://www.nodc.noaa.gov/archive/arc0207/0259304/"`
    *  where `https://www.nodc.noaa.gov/archive/arc0207/0259304/` navigates to the top data directory.
    *  *Note that this does not retain the file structure (just downloads everything into the current directory). I have not worked out how to do that yet.*

**Note**: The time unit in the downloaded `.nc` file can't be parsed by `cftime` directly when loading data via `xarray`. This is because the units are specified as 'days since January 0, 0000', which is incomprehensible to `cftime`. Load the dataset, and then derive the time units accordingly:

```
ds = xr.open_dataset(rootdir+filename,decode_times=False)
ds = ds.assign_coords({'time':cftime.num2date(ds['time'],units='days since 01-01-01')})
```

**Further note**: The longitude coordinate counts from 20, through 180, back to -180, and up to 20 again. The simplest fix is to reassign it to be monotonically increasing:
```
ds['lon'] = ds['lon'].where(~((ds['lon']>20)&(ds['lon']<180)),ds['lon']-360)
```
