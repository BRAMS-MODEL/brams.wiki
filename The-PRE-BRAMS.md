Pre-brams is the first phase to generate the data needed to run the model.

1. You must have the input data, GFS input data or Era5 data. To get the GFS input data use the script bellow to get the data. Edit it and save it with name "getGFS.sh". And then run it passing the date and output dir:

```bash
#!/bin/bash
#script to get GFS data from nomads
if [[ $1 = "-h" || $1 = "--help" ]]
then

echo getGFS.sh YYYY MM DD DIR
echo
echo where
echo
echo YYYY - Year with 4 digits
echo   MM - Month with 2 digits
echo   DD - Day with 2 digits
echo  DIR - Output directory
echo
echo example:
echo
echo getGFS.sh 2020 09 15 ./datain/GFS
echo

exit 0

else

wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f000 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f030 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f036 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f042 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f048 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f006 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f012 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f018 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f024 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f030 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f036 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f042 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f048 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f054 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f060 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f066 
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.$1$2$3/00/atmos/gfs.t00z.pgrb2.0p25.f072 
                                                                        atmos/
mv gfs.t00z.pgrb2.0p25.f000 $4/gfs.t00z.pgrb2.0p25.f000.$1$2$3.grib2                                        
mv gfs.t00z.pgrb2.0p25.f030 $4/gfs.t00z.pgrb2.0p25.f030.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f036 $4/gfs.t00z.pgrb2.0p25.f036.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f042 $4/gfs.t00z.pgrb2.0p25.f042.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f048 $4/gfs.t00z.pgrb2.0p25.f048.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f006 $4/gfs.t00z.pgrb2.0p25.f006.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f012 $4/gfs.t00z.pgrb2.0p25.f012.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f018 $4/gfs.t00z.pgrb2.0p25.f018.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f024 $4/gfs.t00z.pgrb2.0p25.f024.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f030 $4/gfs.t00z.pgrb2.0p25.f030.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f036 $4/gfs.t00z.pgrb2.0p25.f036.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f042 $4/gfs.t00z.pgrb2.0p25.f042.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f048 $4/gfs.t00z.pgrb2.0p25.f048.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f054 $4/gfs.t00z.pgrb2.0p25.f054.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f060 $4/gfs.t00z.pgrb2.0p25.f060.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f066 $4/gfs.t00z.pgrb2.0p25.f066.$1$2$3.grib2
mv gfs.t00z.pgrb2.0p25.f072 $4/gfs.t00z.pgrb2.0p25.f072.$1$2$3.grib2

fi
```
2. Download the CAMS aerosol/chem climatology:
   
   if You will run the model for South America locations: 
   
   ```bash
   wget http://ftp.cptec.inpe.br/pesquisa/bramsrd/BRAMS/files/CAMS-SouthAmerica.tar
   ```
   
   if You will run the model for others locations:
   
   ```bash
   wget http://ftp.cptec.inpe.br/pesquisa/bramsrd/BRAMS/files/CAMS-Globe.tar
   ```
   
   > The climatology files must be downloaded just once. Keep it in some directory for future uses.

3. Setup the namelist file:
   
   go to your bin directory (`cd ..`)
   
   edit the **pre.nml** file
   
   ```bash
   $ARGS_INPUT
   
   !!!!! DATE !!!!!
   
   init_year  = 2021,
   init_month = 02
   init_day   = 03
   init_hour  = 0,
   final_year = 2021
   final_month= 02
   final_day = 04
   final_hour = 00,
   
   !!!!! TIME STEP !!!!!!!
   
   step  = 6, !Timestep in hours
   
   !!!!! ATMOS !!!!!
   atmos_type   = 1, !0=DP, 1=GFS Grib2
   atmos_prefix ='gfs.t00z.pgrb2.0p25.f',
   atmos_sufix  ='.2021020300.grib2',
   atmos_idir   ='./data/GFS_0p25/',
   levels = 23,
   initial_latitude = -70., !initial latitude for domain of model (-90 to 90)  
   final_latitude  = 20., !final latitude for domain of model(-90 to 90)
   initial_longitude = 250., !initial longitude for domain of model (0 to 360)
   final_longitude = 358., !Final longitude for domain of model (0 to 360)
   
   !!!!! CHEM !!!!!! 
   chem_type     = 1, !0 = no Chem, 1 = CAMS 
   chem_idir  = "./data/",
   chem1_prefix ='',
   chem1_sufix  ='-CAMS-EC-2010-2019-AMS',
   
   !!!!! OUTPUT !!!!!
   out_type   = 2, !0=text, 1=VFM, 2=Grads
   out_prefix = 'IC',
   out_sufix  = '',
   out_dir    = './',
   
   $END
   ```
   
   > See that initial and final latitude and longitude must be greater then your domain area of interest. In the case above the area is over South America. For GFS input keep 23 levels. The output is pointed for Grads file. Use it! The model now works with bin file in input.

4. Run the code:
    
    ```bash
    ./prep_1.0
    ```
    
    > A bunch of information will be displayed in screen. If is all ok the IC/CC will be write in IC file at out_dir directory pointed in namelist.