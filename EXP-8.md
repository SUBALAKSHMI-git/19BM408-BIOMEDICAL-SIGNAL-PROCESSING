# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/ffb5e9fd-50cf-4583-9e91-b9695763674d" />
<img width="1177" height="1600" alt="image" src="https://github.com/user-attachments/assets/57cc9dff-2e6e-4066-a797-57bd92163cfb" />



# OUTPUT GRAPH :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/92943804-c75f-4a82-97f1-c58189e211ad" />


# RESULT :
The FIR filter was designed using Hamming window .
<img width="1600" height="532" alt="image" src="https://github.com/user-attachments/assets/e2b394cd-34b2-4fe7-bc20-d3a0a947b4b3" />


