# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/635e39d9-6ff6-4b20-8516-a9846d1f9809" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 11 14 46 AM" src="https://github.com/user-attachments/assets/c1071499-74e2-4d1d-a6fa-f9330b87d2b4" />



# OUTPUT GRAPH :
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/33514441-87c5-47f8-8acd-5166e2a54d0e" />


# RESULT:
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/5b949491-5b56-4ca8-98a1-c4b3cdf1c221" />



