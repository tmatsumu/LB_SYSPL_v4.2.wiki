## Initial setup to run Simulator

### set up the directory structure
`> cd LB_SYSPL_v4.2`

`> cd Simulator`

`> ./init.sh help`

   and follow the instructions

   open init.sh and modify followings
   example) for user, tmatsumu, 
	`dir_simulator==$HOME/LB_SYSPL/LB_SYSPL_v4.2/Simulator/`
	`dir_proj=/group/cmb/litebird/usr/tmatsumu/LB_SYSPL_v4.2/`
   dir_simulator is where the simulator directory is in your account.
   dir_proj is where the data(boresight pointing, tod if generated, output maps, fpdb, input maps, e.t.c.) are stored.   

   then 
   `> ./init.sh mkdir`
   `> ./init.sh cp_db`
   `> ./init.sh gen_global_par`



### set up the directory structure

1. Obtain KEKCC account
Please contact to Tomo, and he can bridge to KEK.
[http://ccwww.kek.jp/ccsupport/ccapply/systemapply/systemapply.html](http://ccwww.kek.jp/ccsupport/ccapply/systemapply/systemapply.html)
[http://ccwww.kek.jp/ccsupport/ccapply/account/index.html](http://ccwww.kek.jp/ccsupport/ccapply/account/index.html)

2. Set up the KEKCC account by installing the basic tools.
Set the account SHELL to be BASH. Login to KEKCC, 

`> bash `

To check your shell, do 

`> echo $SHELL`

The LB_SYSPL might work with tcshrc but didn't confirm to work as it should. 

2. download LB_SYSPL_v4.2 from github as 

`> git clone https://github.com/tmatsumu/LB_SYSPL_v4.2.git`

`> cd LB_SYSPL_v4.2`

`> ./init.sh`

Follow the instruction. 

Create your own directory structures under 

`> mkdir /group/cmb/litebird/usr/your_account_name/LB_SYSPL_v4.2`

`> cd /group/cmb/litebird/usr/your_account_name/`

### Disk space
* The sim with 370 detectors and 1 year long simulation without generating TOD produce 32 GB. 
* After cleaning the npz files, it reduces to 19 GB.
* After cleaning the npy files, it reduces to 261 MB.

## Systematics

### Gain variation

* in par_example.py, the default setting for the gain variation is 

`db_gain=dir_DB+'/gain_db/relgain_flat_bias_0p05.db'`

`gain_type='ideal' `

In order to run the gain variation simulation, you can prepare your own .db file. We currently have the following options to run: 

`gain_type='bias'`

`gain_type='random_r'`

`gain_type='random_c'`

`gain_type='1of_r'`

`gain_type='1of_c'`

For the corresponding .db file, please go and look at 

`> /group/cmb/litebird/simdata/DB/gain_db`

The `_r` and `_c` are random and correlated among the detectors.

[gain variation sim results](gain variation sim results)

***


group_lb (LiteBIRD group "data" directory) as
> cd /home/cmb/your_account_name/group_lb/usr/    （make your own directory under usr）> mkdir your_account_name

Necessary tools to use LB_SYSPL, 
at minimum, 
python (above 2.7)
numpy、scipy
pyfits、healpy
pyephem
There are two options to use above, 
Use the modules which Tomo has installed already.
Install by yourself in your account.
If you decide to use Tomo's installed module, 
Please add the two lines below to your ~/Env/bashrc file.   DO NOT CHNAGE tmatsumu in the path below.

export PYTHONPATH=/home/cmb/tmatsumu/group/tools/usr/local/lib64/python2.7/site-packages/:~/codes/Python:$PYTHONPATH
export PATH=/home/cmb/tmatsumu/group/tools/usr/local/bin:/home/cmb/tmatsumu/group_lb/usr/tmatsumu/tools/custom_install/Healpix_3.11/bin_ifort:$PATH


Once your path is set, re-login and check to see if the module can be loaded properly. 
> python
python > import numpy as np
python > import pylab as py
python > import healpy as h
python > import sqlite3 as sq

Try above and if no error, you are good to go. 
If you want to install your own module, please check kekcc_setup_note.
3, Install LB-SysPipline to your own account
Current version is LB_SYSPL_v3.2. Make our own directory in your account to install LB_SYSPL. 
In this instruction, we call your path to install the LB_SYSPL as your_working_directory.
> cd your_working_directory
> svn co file:////home/cmb/tmatsumu/group_lb/svn_repo/LB_SYSPL_v4.1 LB_SYSPL_v4.1

LiteBIRD > LB_SysPipline_v4.1 > Screen Shot 2016-07-08 at 4.33.34 PM.png
Current tools assume the input maps as inputs
The boresight pointing has to be created prior to running LB_SysPipline by using pyScan.

4, how to generate the LiteBIRD scan using pyScans?
from your_working_directory, go to below as
> cd pyScans
> ./init.sh (one time only action. do what's printed)
then move to your_work_directory/pyScans/gen_run/
take run_20140205_1.sh as our example
rename the file as run_example.sh
modify a few things in run_example.sh
dir_bin to your own your_working_directory
set the parameters as you like.
once you finish specifying the parameters, make the run_exmaple.sh executable and run as 
> ./run_exmaple.sh
 the output should appear in symbolic link at your_workdirectory/pyScans/dataout@
LiteBIRD > LB_SysPipline_v4.1 > LBScanL2.png
Below are for generating TOD using the generated pointing above, mapmaking, computing simple Cl
5, How to run, 1? One time only action.
one time only action after installing the LB_SYSPL after executing svn co.
> cd LB_SYSPL_v4.1
> init.sh
> init.sh help 
（read and do what's printed)
> init.sh mkdir
 
> cd LB_SYSPL_v4.1/Simulator
> less README
（read and it tells you modifying globalParams file）
> init.sh
> init.sh help
（read and do what's printed)
> init.sh mkdir
6, How to run, 2? (general instruction to execute the codes)
Execute the existing file, run_20141009_140GHz_TQU.sh.
> cd LB_SYSPL_v4.1/Simulator/gen_run
> emacs par_20160705_140GHz_TQU.py　(setup the configuration for the simulation in this file. In order to generate the TOD, switch a 'gen_tod' flag from N to Y. The default setting is N.
> emacs run_20160705_140GHz_TQU.sh　(specify the run_name, obs_time, detector_count. The default is 2 days long and 10 detectors (=5 pixels). The maximum detector to run 370 pixels and the longest os_time to run is 365 days (pointing limited).) 
> ./run_20160705_140GHz_TQU.sh init
The end of the initialization to run the pipeline. After the action of 'init', it generates the output directory and xml file to run the pipeline. Check to see if a corresponding xml file is generated in LB_SYSPL_v3.2/Simulator/xml/. 
The next step is to run the code with an option to generate the TOD. ( When the flag 'gen_tod' is  'N', the TOD is only generated in the memory, and it won't be saved and move to the mapmaking stage directly. 
In order to run the generating the TOD and mapmaking stage, do below. 
> ./run_20160705_140GHz_TQU.sh mm
> bjobs　(this command is to check the job status.) 
Check if the job is running properly by using bjobs. One batch job process corresponds to 1 day worth of data with all the detectors. 
The initial setting is for two days of observations and 10 detectors (5 pixels). Note that this mapmaking is NOT accounting the HWP mapmaking but rather differencing pixel mapmaker and thus the detector count has to be always even in order to run properly.  It takes about 15 min to run 1 day long job with 370 detectors. For 1 year of observational time, it takes 30 min since all the jobs (365 jobs) do not run simultaneously. See the details of the KEKCC job system (KEKCCのジョブシステム).
Wait until it runs with coffee... 
once the bjobs tells you that the job is done, then run the line below. 
> ./run_20160705_140GHz_TQU.sh coadd
> bjobs
The above code compiles separated jobs that generates a daily map to one. It should only takes a few min. 
check the output as
> cd ../data_proj/SimedMaps/RunJob/run_20160705_140GHz_TQU/png/coadd_map1/
> ls
mapAA_sum.png  mapAB_sum.png  mapBB_sum.png  mapCN.png  mapH.png  mapQ.png  mapTd_sum.png  mapT.png  mapU.png  maskpol.png
> display mapT.png
> display mapQ.png
> display mapU.png
> display mapH.png
などなど。
You should be able to see things as below

T	Q	U	H
input map
CMB only（gaussian beam is convolved with sigma=32arcmin）
LiteBIRD > LB_SysPipline_v4.1 > tmpTin.png
LiteBIRD > LB_SysPipline_v4.1 > tmpQin.png
LiteBIRD > LB_SysPipline_v4.1 > tmpUin.png

calculated map
Q,U were not solved fully

LiteBIRD > LB_SysPipline_v4.1 > mapT.png
LiteBIRD > LB_SysPipline_v4.1 > mapQ.png
LiteBIRD > LB_SysPipline_v4.1 > mapU.png
LiteBIRD > LB_SysPipline_v4.1 > mapH.png

Check the TOD next. If you are in  Simulator/gen_run, do below to check the generated tod files.
> ls ../data_proj/SimedMaps/RunJob/20160705_140GHz_TQU/day0/tod/*
if you see many lists, then good. 
Look at TOD to see what's inside. There is a sample script that will allow you to see the tod as below
> python ../src/script_todio.py ../xml/xml_par_20160705_140GHz_TQU.xml day1 tod1
The two panel plots will be generated. Top: two paired pixel (top and bottom) vs 1 day long of time. Bottom: top-bottom vs 1 day long of time. The unit is the same unit as the input map.
LiteBIRD > LB_SysPipline_v4.1 > tmptod.png
input map does not have a dipole at the moment but CMB fluctuation only, and thus the top panel is the CMB T. The bottom is diff of the two pixels and thus the non-zero signal corresponds to the CMB polarization. 
if the job runs properly so far, run the script below to clean up some of the files (mid products) that take the directory size. 
> ./run_20160705_140GHz_TQU.sh clean_npy
the generated fits files can be found below. Do anything you want with these. The rest of the steps are to calculate the Cl using anafast. 
> ls ../data_proj/SimedMaps/Runlog/20160705_140GHz_TQU/coadd_map/coadd_map1/
Compute the Cl using anafast. The run time is nearly instantaneous. 
> ./run_20160705_140GHz_TQU.sh anafast
Plot the computed Cl. 
> ./run_example.sh plot_anafast 32 (32 is the Gaussian beam size in arcmin in order to deconvolve.)
> display ../data_proj/SimedMap/RunJob/20160705_140GHz_TQU/png/coadd_map1/Cl_anafast.png
You should be able to see the map like below. The fact that the output Cl doesn't look like the input is because this run only covers 2 day long of the sky and thus it doesn't cover the full sky and yet using anafast to compute the Cl. For more proper Cl estimation, one should use more sophisticated tools to estimate with the mask.
LiteBIRD > LB_SysPipline_v4.1 > Cl_anafast.png
I recommend to use anafast with the full sky data. 
Create the TOD by adding your own systematics to it, e.g. adding glitch or add the noise, and make map using the newly created/processed TOD. 
the generated TOD is stored in 
data_proj/SimpedMaps/RunLog/20160705_140GHz_TQU/day*/tod
Create a new directly for a new tod, see example as below

[tmatsumu@ccw02 20160705_140GHz_TQU]$ pwd
/home/cmb/tmatsumu/develop/LiteBIRD/projects/LB_SYSPL_v4.1/Simulator/data_proj/SimedMaps/RunLog/20160705_140GHz_TQU
[tmatsumu@ccw02 20160705_140GHz_TQU]$ ls
day0  day1  input_npy  log  par  processedPix.npy  xml_par_20160705_140GHz_TQU.xml
[tmatsumu@ccw02 20160705_140GHz_TQU]$ cd day0/
[tmatsumu@ccw02 day0]$ ls
map_all.npz  mapfilelist.db  Tod  tod_mod1
[tmatsumu@ccw02 day0]$ ls tod
tod0.npz  tod1.npz  tod2.npz  tod3.npz  tod4.npz
[tmatsumu@ccw02 day0]$ ls tod_mod1/
tod0.npz  tod1.npz  tod2.npz  tod3.npz  tod4.npz
the original tod is stored in a directory called 'god'. The directory called 'tod_mod1' is a new directory that stored the processed tod. One can make any name to this new holder. 
The new tod is expecting to process the file format (python numpy format) as 
 np.savez(your_directory_path+'/tod_mod1/tod'+str(i_pix), \
                             top_tod=top_tod, \  # top tod
                             bot_tod=bot_tod, \  # bottom tod 
                             i_pix=i_pix, \　# the pixel numbers 
                             pix_list=pix_list, \　# pixel number list. 
                             top_ptg_out=top_ptg_out, \　# detector pointing for top
                             bot_ptg_out=bot_ptg_out, \　# detector pointing for bottom
                             hwpang=hwpang, \  # HWP angle. if no HWP, it only has zero. 
                             ptg_idx=ptg_idx, \　　＃pointing index。
                             hscan_idx=hscan_idx, \　　＃half-scan index。
                             help='keywords: top_tod, bot_top, i_pix, pix_list, top_ptg_out, bot_ptg_out, hwpang, ptg_idx, hscan_idx')
The way I am using is to read the tod and do whatever I want to do to the top_tod and bot_tod. For the rest, I just leave it as they are. 
How to read the tod file is below.
> out = np.load(your_directory_path+'/tod'+str(i_pix)+'.npz')
> print out['help']
> keywords: top_tod, bot_top, i_pix, pix_list, top_ptg_out, bot_ptg_out, hwpang, ptg_idx, hscan_idx
>
> top_tod = out['top_tod']
> bot_tod = out['bot_tod']
> top_ptg_out = out['top_ptg_out']
> bot_ptg_out = out['bot_ptg_out']
> hwpang = out['hwpang']  # 追記 2014-2-25
> hscan_idx = out['hscan_idx']
> ptg_idx = out['ptg_idx'].item()
> s_idx = ptg_idx["s_idx"]; e_idx = ptg_idx["e_idx"];
Once processed TOD is saved in the directory you created in a few steps back, here is how to make a map of the newly made TODs.
> cd gen_run
> ./run_20160705_140GHz_TQU.sh extTODmm tod_mod1
'tod_mod1' is the directory name, which you have given in a few steps back.
Once the mapmake is done (check bjobs), then coadd the daily map. 
> ./run_20160705_140GHz_TQU.sh extTODmm_coadd tod_mod1
By executing above, you create 
data_proj/SimedMaps/RunLog/20141009_140GHz_TQU/coadd_map/coadd_map1_tod_mod1/*.fits
data_proj/SimedMaps/RunLog/20141009_140GHz_TQU/png/coadd_map1_tod_mod1/*.png
You can check the map based on the new TOD and also compute the Cls by 
> ./run_20160705_140GHz_TQU.sh extTODmm_anafast tod_mod1
Once above batch job is done, do
> ./run_20160705_140GHz_TQU.sh extTODmm_plot_anafast tod_mod1
Check the output at
data_proj/SimedMaps/RunLog/20160705_140GHz_TQU/coadd_map/coadd_map1_tod_mod1/*.fits
data_proj/SimedMaps/RunLog/20160705_140GHz_TQU/png/coadd_map1_tod_mod1/*.png

7, how to edit par_*.py
LB_SYSPL_v0.0のpar_*.pyについて
LB_SYSPL_v4.1 par_example.py


8, Others
relative gain
check the file in /home/cmb/tmatsumu/develop/LiteBIRD/projects/20160705_LBBasicMM/Mapmake/src_sqdb/run_LBGainSQDB.sh
> cd /home/cmb/tmatsumu/develop/LiteBIRD/projects/20160705_LBBasicMM/Mapmake/src_sqdb
> ./run_LBGainSQDB.sh
FPDB
default is reading from data_proj/DB/fpdb/LB_HFW_example.db: 5 wafers consist of HFW that contains the FP information like pixel position, angle, top and bottom. 
LiteBIRD > LB_SysPipline_v4.1 > LB_HFW_example_v2.png
9, Shared data
The shared data is at KEKCC /group/cmb/litebird/simdata/ 
DB
fp_db
gain_db
gain_db
Maps
Scans
10, FAQ
idx	問題	解決方法	解決しない場合、次のトライアル
１	bsub jobがコケる。	
Mapmaker/RunJob/　以下に、実際の実行ファイルがある。
Mapmaker/RunJob/YourJobName/YourJobName.o　ファイルは実行ファイルのログなので、これを見ると、エラーメッセージがあるはず。

２	
Mapmaker/gen_run　にて
>./run_par_YourJobName.sh init 
がコケる。
設定SHELLがbashかどうかチェック。
> echo $SHELL
でチェックできる。bashでない場合は、ログインした後
> bash
でbashになります。permanentにbashにするには ~/Env/bashrc.post に直接書き込む。

3	fitsファイルのmapを見たい	

> cd /Simulator/debug
> python view.py path_to_fits_file.fits field range title
path_to_fits_file.fitsは例えば　/group/cmb/litebird/simdata/Maps/CMB/CMB/band40/cmb_map_band40.fits
field = 0 (T), 1 (Q), 2 (U)
range 100
title 好きなタイトル