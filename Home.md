Heart rate data sources:
https://www.ecri.org/components/Pages/AHA_ECG_USB.aspx?tab=3

https://www.shimmersensing.com/images/uploads/docs/Shimmer3_ECG_Sample_Data.zip

http://ecg.mit.edu/

From parsescp.c:
In the .dat file, the first 24 bytes contain the first sample of each signal,
in the standard order as for the .txt file.  As in the .ecg files, each sample
is represented as a big-endian 16-bit two's complement signed integer.  The
next 24 bytes contain the second sample of each signal, etc.