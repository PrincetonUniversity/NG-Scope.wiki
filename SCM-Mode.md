In SCM Mode, NG-Scope can scan all 4G cells around the USRP probe and perform several measurements for each cell, like Bandwidth, Tx power, RSRP, etc. 

SCM Mode can be activated by setting the "scm_mode" field in the config file( add "scm_mode= true" in the config file).
In SCM Mode, NG-Scope will run until both SIB1 and SIB2 are decoded and outputs the following files:

* cell_type.json containing:
{
"frame_type": "FDD",
"bandwidth": "20",
"centerFreq": "1940.0"
}
* cellCfg.json containing
{
"mcc": "310",
"mnc": "410",
"tac": "781",
"id": "8694280",
"enb_id": "33962",
"pdsch_reference_signal_power_dbm": "19"
}


Coupled with cellscanner, scripts provided in the "scm_scripts" folder can be used to list all cells that the USRP probe can hear, scan each of those cells for SIB1 and SIB2, and output measurements (including approximate location of the cell tower). Note that you would require a Google geo-location API key to access the location feature. 


The following steps can be followed to perform this function:

* Build NG-Scope
* Copy the scripts in the "scm_scripts" folder into the "build/ngscope/src". Add the Google API-Key to the "generateSCMs.py" script. 
> If the API-Key is not provided, the location of the cell tower will not be available at a default value of (LAT: -10000, LNG: -10000) is returned.
* go to "build/cellscanner/source" and run the command: ./cellscanner "cell_scan_results.json" 1 <Region (0: All, 1: USA, 2: Europe)>
> This will generate "cell_scan_results.json" containing a list of all the cells heard by the USRP probe.
* Go to "build/ngscope/src" and run generateSCMs.py.
> This script will cycle through all the cells detected by CellScanner and generate SCM measurements for each of them. Any config file required to run NG-Scope is internally generated. 


Example output: 

[{"frame_type": "FDD", "bandwidth": "5", "centerFreq": "1952.5", "lat": 40.3570019, "lng": -74.6540136, "accuracy": 1815.484, "mcc": "310", "mnc": "410", "tac": "781", "id": "8694451", "enb_id": "33962", "pdsch_reference_signal_power_dbm": "21"}, {"frame_type": "FDD", "bandwidth": "10", "centerFreq": "1960.0", "lat": 40.3538509, "lng": -74.6531421, "accuracy": 1446.869, "mcc": "310", "mnc": "260", "tac": "22246", "id": "11141897", "enb_id": "43523", "pdsch_reference_signal_power_dbm": "18"}


