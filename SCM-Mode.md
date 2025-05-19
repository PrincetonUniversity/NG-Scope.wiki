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