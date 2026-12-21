# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/f772d4cd-3e65-410a-92a5-b67132c059b0" />
<img width="1083" height="1600" alt="image" src="https://github.com/user-attachments/assets/dacc1149-c59b-49d4-b341-3d8d04473b5d" />



# OUTPUT GRAPH :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/b95d7cbd-e838-4f0f-8079-fe3335065f47" />


# RESULT :
<img width="1600" height="597" alt="image" src="https://github.com/user-attachments/assets/10c51466-fc83-4d4a-aa76-691cc3a8f3cb" />

The FIR filter was designed using Hanning window.
