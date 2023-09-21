This page discusses the technical details of dataset encoding. For information about the signal recorded in the dataset, including the bit-level encoding, carrier frequency, packet structure, number of bits, etc., please see [this page]().

# Obtaining

**[VAB PUBLIC DATASETS](https://drive.google.com/drive/folders/1_uM-aFjnOiogVPWIa2CDZNTILj93PXr_?usp=sharing)**

To decompress a specific experiment, run:
`tar xvfjS [FILE]`

Individual trials contain information in the filename about the conditions under which that test was run. These conditions include, but are not limited to:

* Backscatter device (`vanatta4x2`, `array4x2`, `single`, `006A`, etc)
* Data rate (`dr=XXbps`)
* Transmit voltage (`Vrms=XX` or `XXVrms`)
* Range (`XXm`)
* Tx/Rx configuration (i.e. `1m_single_foam_sep` (co-located backscatter, see paper or [homepage](Home)) or `Xm_Xm_hphydro` (collinear backscatter, where the transmitter, receiver, and backscatter device are collinear))
* Depth

Due to rather crude tracking, sometimes certain experimental conditions are not listed in the filename and are implied or deemed irrelevant, in addition to the syntax for how the condition was recorded often changing between platforms. If you have questions about the conditions under which a specific test was run, please reach out to us. 

# Usage

Unless otherwise specified, all datasets are sampled at 44.1 kHz. All datasets are encoded as a binary string of 32-bit integers. Each dataset within an experiment folder represents a single trial of an underwater recording of a communication test. There are two kinds of datasets in the public datasets folder: **multi-channel**, and **single-channel**. Unless otherwise specified, all datasets contain a carrier frequency of 18.5 kHz. 

## Multichannel Datasets

The multichannel datasets contain sampled acoustic information across **seven** hydrophone channels and were taken after the development of VAB's multichannel DFE and MSK representation of FM0. The output ADC format is a signed 24-bit integer, hence the int32 encoding. These datasets are in Fortran-style memory ordering, meaning the time-series column vector of a recording on a single channel is the first $0...N-1$ samples, the second channel is the next $N...2N-1$ samples, and so forth. As an example, the method to convert a dataset from its ADC int32 representation into an $N\times 7$ float32 matrix with numpy would be:

`dataset = np.fromfile(filename,dtype=np.int32).astype("float32").reshape([-1, 7],order='F')[:, :]/(2**23-1)`

The int32 representation was selected due to its superior performance upon lossless compression with bzip2. 

## Single Channel Datasets

The single channel datasets contain sampled acoustic information from a single hydrophone channel. These datasets are encoded as a complex float32 representation, where the real part is the V_pos of the differential hydrophone signal and the imaginary part is the V_neg of the differential hydrophone signal. To import the dataset in numpy, run:

`dataset = np.fromfile(filename,dtype=np.csingle)`

With some single channel datasets, the imaginary part contains no information, in that case the data is simply contained within the real part. If the imaginary part contains a signal, then run `dataset = np.real(dataset) - np.imag(dataset)` to extract the full differential signal. Typically, differential channels will be marked with "_diff" somewhere within the filename. 
