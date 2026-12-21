# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/30ebbc9e-89ff-47be-85fc-1a4f30b7c6bf" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/9aa56bab-ce75-4c30-b425-091f496f3c5c" />



# OUTPUT GRAPH :
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/1fb0caf3-2d47-4b34-9cbf-9ea3ec7928f9" />


# RESULT :
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/b16ae51b-9b40-4b4b-a8db-1861ddf8b0b4" />

The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

