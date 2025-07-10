# RDR to FMSDR Step
Modify `mirs/scripts/run_AWS_download.sh` : 
```
  --local_data_dir="/discover/nobackup/projects/hympi/nshahrou/data/" \.      change to data/ExternalData/rdr/n21_atms/2024-10-30/. (CDATE)
  --sdate="2024-10-30-00" \          CDATE
  --edate="2024-10-31-18" \          CDATE
  --cdata_name="ATMS-NOAA21"         you need to run for  both ATMS-NOAA21-GEO' and 'ATMS-NOAA21'
```
Then run `sh  run_AWS_download.sh` \
This will grab the ATMS TDR and GEO files from AWS and will place them in your local directory.\
Make sure they are saved in this folder (change for your date) : `mirs/data/ExternalData/rdr/n21_atms/2024-10-30`. \

In `setup/n21_pcf_daily_product.bash`.  change rootPath to your path `rootPath=/discover/nobackup/projects/hympi/nshahrou/mirs/`. \
Toward the bottom of `setup/n21_pcf_daily_product.bash` at  the S E C T I O N   O F   S W I T C H E S (W H I C H   A P P L I C A T I O N   T O   R U N). turn off all the steps by switching them to 0 except the first 4 lines:
```
step_rdr2tdrSensor1=1   #RDR->TDR (Sensor1)
step_mergeNedt=1        #MERGE NEDTs (Sensor1 and Sensor2)
step_tdr2sdrSensor1=1   #TDR->SDR (Sensor1)
step_fm=1       #FOOTPRINT MATCHING
```
from `mirs/scripts` folder run `./n21_scs_daily_product.bash 2024-10-30`. \
This will generate the ATMS fmsdr files for each tdr you downloaded \

# NWP Step
Modify `mirs/scripts/run_AWS_download.sh` : 
```
  --local_data_dir="/discover/nobackup/projects/hympi/nshahrou/data/" \.      change to data/ExternalData/rdr/n21_atms/2024-10-30/. (CDATE)
  --sdate="2024-10-30-00" \          CDATE
  --edate="2024-10-31-18" \          CDATE
  --cdata_name="ATMS-NOAA21"         you need to change this to  "GFS"
```

Modify `scripts/extract_gfs.sh`
```
dir_in="/discover/nobackup/projects/hympi/nshahrou/data/GFS/"
dir_out="/discover/nobackup/projects/hympi/nshahrou/mirs/data/ExternalData/gridNWP_analys/". this needs to be output file in your mirs/data
```
Run it `sh extract_gfs.sh 20241030`
This step read the grib files you got from AWS and extracts and dump the variable needed by nwp step into binary files  
Now again in `setup/n21_pcf_daily_product.bash` you can turn off the steps in rdr and turn on :  
```
step_nwp=1
step_fwd=1
```
then from `mirs/scripts` folder run `./n21_scs_daily_product.bash 2024-10-30`. \
This step colocates GFS variables into ATMS locations and then simulate TBs from the GFS variables at ATMS locations (Note: This step needs the ATMS fmsdr files from the previous step)

# 1DVAR Step
For this step in `setup/n21_pcf_daily_product.bash` you can turn off the nwp steps and turn on :  
```
step_fmsdr2edr=1        #FMSDR->EDR
step_vipp=1     #VERTICAL INTEGRATION AND POST PROCESSING
```
then from `mirs/scripts` folder run `./n21_scs_daily_product.bash 2024-10-30`. \
These 2 steps generates the retrievals for every fmsdr file that was generated in the rdr step

# Figs generation 
For this step to get the retrieval figures and comparisons to GFS products turn off the previous steps and turn on : 
```
step_grid=0     #Gridded LEVEL III DATA GENERATION
step_figsGen=0  #FIGS GENERATION
step_biasFigsGen=0      #BIAS FIGS GENERATION
```
Then from `mirs/scripts` folder run `./n21_scs_daily_product.bash 2024-10-30`.\
These steps are run by IDL make sure you loaded IDL and set the correct IDL path in `setup/n21_pcf_daily_product.bash` \
`idl=/discover/vis/exelis/idl/idl85/bin/idl # On Discover`. \
The Retrieval plots will be in : \
`mirs/data/TestbedData/Outputs/figs/n21_atms/2024-10-30`\
The comparison plots will be in :  \
`mirs/data/TestbedData/PerfsMonitoring/n21_atms/2024-10-30`