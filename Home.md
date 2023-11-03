- [Introduction](#introduction)
- [Build Instructions](#build-instructions)
  * System Requirement
  * Essential Libraries Requirement
  * RF front-end Driver
  * NG-Scope Installation
- [Execution Instructions](#execution-instructions)
- [Configuration](#configuration)

# Introduction
NG-Scope is a versatile system designed to support the efficient decoding of control channels from multiple base stations. From a block-level processing perspective, data flows through NG-Scope as follows:

1. Signal Reception and Synchronization: NG-Scope receives wireless signals from a cell and performs cell synchronization using the PSS and SSS signals transmitted by the corresponding base station. This process ensures accurate timing alignment with the cell's subframes.

2. Subframe Segmentation: Upon successful synchronization, NG-Scope identifies the boundaries of each subframe and divides the received IQ data into segments of 1ms, representing individual subframes. All IQ segments are then stored inside a dedicated subframe buffer.

3. Parallel DCI Decoding: NG-Scope optimizes its performance by implementing a thread pool for DCI decoding. Multiple decoder instances are spawned to efficiently decode the control channel of each cell simultaneously. By doing so, the system avoids excessive subframe buffering and ensures real-time processing.

4. DCI Message Storage: The decoded DCI messages are temporarily stored inside a DCI buffer. As the decoding occurs in parallel, the sequence of decoded DCIs may not be in chronological order initially.

5. Status Tracker: To handle the out-of-order decoded DCIs, NG-Scope implements a Status Tracker. This component fetches the decoded DCIs from the buffer, orders them sequentially, and stores them in a ring buffer. Each cell has a separate ring buffer to maintain its decoded DCI messages.

6. DCI Logging: With the DCIs now properly ordered by the Status Tracker, NG-Scope implements a DCI logger to log the decoded DCIs. The logged DCIs are presented in the correct order, providing a clear and accurate representation of the control channel data.

7. GUI Visualization: NG-Scope goes a step further by implementing a user-friendly GUI that allows users to visualize the decoded DCI messages. This intuitive interface enhances the overall user experience and facilitates data interpretation.

8. DCI Streaming via Network: To enable remote access and sharing of decoded DCIs, NG-Scope includes a DCI Sink. This component streams the decoded DCIs to remote locations via the network, allowing seamless data transfer and analysis.

9. Real-Time Processing Library: NG-Scope incorporates a powerful real-time processing library that operates on the DCIs stored inside the ring buffer. Standard functions, such as calculating the cell's bandwidth usage and the capacity of individual mobile devices, are provided. Additionally, the library is designed to be easily extensible for the implementation of further functionalities.

In conclusion, NG-Scope offers a comprehensive and efficient workflow for decoding control channels from multiple base stations. Its parallel processing capabilities, intelligent data ordering, and user-friendly features make it an invaluable tool for analyzing and interpreting cellular communication data in real-time.


# Build Instructions
## System Requirement
We have tested NG-Scope on Ubuntu 16.04, 20.04 and 22.04. To guarantee the performance, we strongly recommend installing NG-Scope on these versions of Ubuntu. If you have tested on other versions of Ubuntu, please let us know.

## Essential Libraries Requirement
1. For example, on Ubuntu 16.04, we can install the required libraries via the following command:  
```
sudo apt-get install cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev
``` 
Note that depending on your flavor and version of Linux, the actual package names may be different.  

2. We need to install the [srsgui](https://github.com/srslte/srsgui), a GUI tool for showing realtime results. On Ubuntu 16.04, we can install srsgui via the following commands:  
```
git clone https://github.com/srsRAN/srsGUI.git
cd srsGUI  
mkdir build  
cd build  
cmake ../  
make  
sudo make install
```
3. We also recommend to install [gnuradio](https://github.com/gnuradio/gnuradio) for the required [VOLK](https://github.com/gnuradio/volk). On Ubuntu, you can install gnuradio via the following commands:
```
sudo apt install gnuradio
sudo apt-get update
sudo apt install gnuradio
```

## RF front-end Driver
We need to install the RF front-end driver. The required RF front-end depends on which kind of software-define-radio you use. We only tested NG-Scope on USRP, which requires [UHD](https://github.com/EttusResearch/uhd). We recommend to install UHD using the binaries provided by Ettus Research, via the following commands:
```
sudo add-apt-repository ppa:ettusresearch/uhd
sudo apt-get update
sudo apt-get install libuhd-dev libuhd003 uhd-host
```

## NG-Scope Installation
1. Download and build NG-Scope:
```
git clone git@github.com:YaxiongXiePrinceton/NG-Scope.git
cd NG-Scope
mkdir build
cd build
cmake ../
make
make test
```
2. Install NG-Scope:
```
sudo make install
```
Then call `srsran_install_configs.sh` script with either user or service as first parameter:
```
E.g. ./srsran_install_configs.sh user    // to install all config files to /root/.config/srsran
E.g. ./srsran_install_configs.sh service // to install all config files to /etc/srsran
```
# Execution Instructions
If you have installed the software suite in the previous steps, you may just start NG-Scope with default parameters in the config file.
```
cd ngscope/src/
```
Then call `ngscope` script with mandatory and optional parameters:
```
./ngscope -c <Config File>         // [Mandatory] NG-Scope configuration file.
./ngscope -s <SIB Output File>     // [Optional] Output file where the decoded SIB messages will be stored.
./ngscope -o <DCI Output Folder>   // [Optional] Output folder where DCI logs will be stored.
./ngscope -h                       // [Optional] Show this menu.
```
Note that the default config file is in `~/NG-Scope/ngscope/config/` folder after installation.
# Configuration
Default configuration is done through the "config.cfg" file under the "config" folder.
```
nof_rf_dev = 1;                // represents that the number of RF Device in used is 1.
rnti = 9185;                   // represents that the RNTI of UE is 9185.
disable_plot = false;          // .
remote_enable = false;         // if True, NG-Scope is able to send DCI to remote clients.
decode_single_ue = false;      // if True, NG-Scope only decodes DCI of UE with 9185 RNTI.

rf_config0 = {                       // configuration of the 1st RF Device.
  rf_freq      = 2127500000L;
  N_id_2       = -1;
  rf_args      = "serial=180015";    // represents the identifier of the 1st RF Device.
  nof_thread   = 3;                  // represents that the number of DCI decoder is set to 3.
  disable_plot = true;
  log_dl       = true;
  log_ul       = true;
}

dci_log_config = {
  log_dl       = true;
  log_ul       = false;
  log_interval = 5;
}
```