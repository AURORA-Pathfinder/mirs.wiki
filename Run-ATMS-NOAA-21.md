# RDR to FSDR Step
Modify `mirs/scripts/run_AWS_download.sh` : 
```
  --local_data_dir="/discover/nobackup/projects/hympi/nshahrou/data/" \.      change to data/ExternalData/rdr/n21_atms/2024-10-30/. (CDATE)
  --sdate="2024-10-30-00" \          CDATE
  --edate="2024-10-31-18" \          CDATE
  --cdata_name="ATMS-NOAA21"         you need to run for  both ATMS-NOAA21-GEO' and 'ATMS-NOAA21'
```

In `setup/n21_pcf_daily_product.bash`.  change rootPath to your path `rootPath=/discover/nobackup/projects/hympi/nshahrou/mirs/`
Toward the bottom of `setup/n21_pcf_daily_product.bash` at  the S E C T I O N   O F   S W I T C H E S (W H I C H   A P P L I C A T I O N   T O   R U N). turn off all the steps by switching them to 0 except the first 4 lines:
```
step_rdr2tdrSensor1=1   #RDR->TDR (Sensor1)
step_mergeNedt=1        #MERGE NEDTs (Sensor1 and Sensor2)
step_tdr2sdrSensor1=1   #TDR->SDR (Sensor1)
step_fm=1       #FOOTPRINT MATCHING
```
from `mirs/scripts` folder run `./n21_scs_daily_product.bash 2024-10-30`.


# NWP Step
Modify `mirs/scripts/run_AWS_download.sh` : 
```
  --local_data_dir="/discover/nobackup/projects/hympi/nshahrou/data/" \.      change to data/ExternalData/rdr/n21_atms/2024-10-30/. (CDATE)
  --sdate="2024-10-30-00" \          CDATE
  --edate="2024-10-31-18" \          CDATE
  --cdata_name="ATMS-NOAA21"         you need to run for  "GFS"
```

Modify `scripts/extract_gfs.sh`
```
dir_in="/discover/nobackup/projects/hympi/nshahrou/data/GFS/"
dir_out="/discover/nobackup/projects/hympi/nshahrou/mirs/data/ExternalData/gridNWP_analys/". this needs to be output file in your mirs/data
```
Run it `sh extract_gfs.sh 20241030`
in Progress....
# 1DVAR Step

# Figs generation 