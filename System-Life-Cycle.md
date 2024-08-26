# System Life Cycle: CRISP-DM

![Picture 4](https://github.com/user-attachments/assets/636de3c8-510e-472d-8d38-f98ace57b075)

## 1.1. Planning and Requirements

### 1.1.1. Requirements Gathering

**Digital System Requirements**
- The digital system needs to provide real-time fault analysis from live data.
- Create synthetic data outputs which can be compared.
- High-level fault classification.
- Dashboard application to display live model predictions.

**Testbed Requirements**
- Control of bearing rotation at fixed speeds with the use of a speed controller.
- Simple pulley drive system connecting DC motor to the drive axle.
- Multiple bearings to inflict damages on them.
- Audio and speed sensors to collect data.
- Microcontrollers for interacting with sensors and transmitting live data over WiFi.

### 1.1.2. Scope and Constraints

- Time constraints won't allow for data aggregation across a bearing's full lifespan, so the model will have to use perfect and absolute failure mode bearings to identify when they are faulty.
- Due to budget constraints, the project is limited to using low-end sensors and equipment, which could affect the quality and effectiveness of the recorded data.

## 1.2. Design and Architecture

### 1.2.1. Testbed Design

- The initial concept for the testbed was designed within the CAD software Fusion360 to determine the correct size of the rig.
- A number of fixtures were designed, such as the one mounting the motor. These will be produced through 3D printing to help reduce production costs.

### 1.2.2. System Architecture

- The testbed speed will be controlled manually by the user to avoid complexity and possible loss of control.
- The sensors will be positioned close to the bearing with inflicted damage.

### 1.2.3. Component Selection

- The bearings chosen for this rig are the UCFL102, which offer a sturdy construction and are easily mounted with two bolts.
- A second-hand 12V drill motor will be used to provide rotation.
- The pulley system will utilize GT2 drive pulleys and belts as they are easy to install and relatively inexpensive.
- A 12V PWM variable speed controller is required to control the speed accurately.
- Two microcontrollers will be used: the Arduino BLE33 will sample the live data due to its large RAM size, and an ESP8266 will transfer data over WiFi.
- A MAX4466 Electret microphone is to be used for audio data sampling.
- The speed will be captured using a A3144 hall effect sensor.

![Picture 5](https://github.com/user-attachments/assets/bef5526b-c0ce-4215-b5dc-28ee8f809334)

## 1.3. Construction and Setup

### 1.3.1. Testbed Construction

- As shown in the image to the right, the test rig was constructed from a wooden frame to allow for easy assembly.
- To create the damaged bearings, an angle grinder and hacksaw were used to cut slots into the steel casings.

### 1.3.2. Sensor Installation

- The sensors were carefully mounted around the bearings to ensure optimal data production.

### 1.3.3. Calibration and Configuration

- The microphone was calibrated by recording samples of audio, converting them into .wav files, and comparing the output.

![Picture 6](https://github.com/user-attachments/assets/5cfe42f4-412d-4020-bc13-305a3783dfb0)

![Picture 7](https://github.com/user-attachments/assets/d3ca9923-b8c0-46c5-bdc7-a71f8c75013c)


github.com/user-attachments/assets/18f01059-96af-4457-b864-af4fbd0b3b4c)

## 1.4. Data Collection and Preparation

### 1.4.1. Data Acquisition

- As shown in the figure above, the data pipeline had two main paths.
- RPM data was sampled and transmitted using the ESP8266 over WiFi.
- As one second of audio data consisted of 44.1K values, it needed to be transmitted through serial to reduce latency.

### 1.4.2. Data Preprocessing

- A Python script was used to read in the serial data and convert it into an audio file.
- The audio file was then converted into a MEL spectrogram image and saved locally.
- This process was repeated to create datasets for each bearing type across four constant speeds.
- Exploratory Data Analysis such as FFT and histogram distributions were performed on the collected data to identify trends and confirm the data aligns with theoretical responses for bearing faults.

![Picture 8](https://github.com/user-attachments/assets/c70760a5-b6e5-4fa9-8f78-0c54e034da29)

## 1.5. Model Development

### 1.5.1. Model Selection and Training

- Selection of the machine learning models for this project was based on insights gained from research papers and case studies.

#### 1.5.1.1. SVM

- Bearing fault classification can be achieved through a Support Vector Machine (SVM) model. This model will determine the data complexity and features and calculate optimal boundary conditions to group the data. If new data is fed into the trained model, it will accurately place it within the most relevant data cluster.

#### 1.5.1.2. VAE

- Through the process of training Variational Autoencoders with the bearing datasets, the model can learn the key features within the data and produce accurate synthetic data based on varying input conditions.

### 1.5.2. Synthetic Data Analysis

- To ensure the synthetic data generated by the VAE is of high quality, it can be compared against original training data.
- Pearson's Correlation Coefficient can determine whether the spectrograms are similar by comparing the linear relationships between the image frequencies.
- Histogram Analysis compares the pixel density distribution of both spectrograms.

## 1.6. Integration and Testing

### 1.6.1. System Integration

- Data transfer within the system was made possible through serial communications for audio data and MQTT WiFi protocols for low data volume RPM values.
- All trained models and comparison techniques were combined into a dashboard application. This displays synthetic data and fault predictions in real-time.

### 1.6.2. System Testing & Result Analysis

- While the application is operating, the user altered test rig conditions such as RPM speed and swapping bearing types. This resulted in a live response to the new data and provided accurate prediction estimates for the fault type.
