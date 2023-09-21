This page discusses how to use the USRP binaries for data transmission to the VAB switching board. 

# Installation

You may choose to [build the UHD binaries from source](https://files.ettus.com/manual/page_build_guide.html) or install the using your systems package manager (we recommend [Homebrew](https://brew.sh/) for Mac OSX users). 

**Linux**:
1. `sudo apt-get install libuhd-dev uhd-host`

**Mac OSX**:
1. `brew install uhd`

# Compilation

In the `usrp` folder, run

`mkdir build && cd build && cmake ../ && make -j`

# Usage 

You may use the USRP binaries directly from the command line, but we also have a number of shell scripts in the `vanatta/tools` folder that will help you get a feel for the arguments the correct usage. We use the [LFRX](https://www.ettus.com/all-products/lfrx/) and [LFTX](https://www.ettus.com/all-products/lftx/) daughterboards for receiving and transmitting. 

### `run_rx_tx_samples_to_file`

This is our most commonly used script, use to simultaneous transmit and receive. Use the MATLAB script in `vanatta/src/matlab/tx_data_generator` to generate the binary file to be transmitted (on the real part). Then go into this shell script and modify the `--tx-file` argument to read from that generated file. Make sure to specify the correct motherboard IP address (`--args`), the sample rate (`--tx-rate`, the same used in the generator script), and the number of samples (`--nsamps`) to receive. We recommend leaving the other arguments as they are. 

Note that `--nsamps` controls how many samples are **received**, not transmitted. The executable will transmit until `--nsamps` are received. If `--nsamps` is shorter than the length of the transmit file, the executable will terminate at `--nsamps` and not all of the data will be transmitted. 

Since this file both transmits and receives at the same time, we typically specify the `--rx-file` to be a dummy file, like `dummy.dat`, since we only use this script for transmission and not reception (the [Reader](Reader.md) is used for carrier wave transmission and hydrophone reception). 

Once you have the shell script setup, connect the TX_A channel to the proper [SMA input connector on the switching board](Backscatter#data-input) and execute the file. 