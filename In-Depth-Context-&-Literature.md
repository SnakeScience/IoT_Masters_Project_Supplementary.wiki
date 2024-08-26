## 1.1. Bearing Fault Detection Basics

Bearings are used within every form of heavy-duty machinery to provide smooth rotational movement and to distribute axial loads. When they are under extreme or repetitive operation, scheduled maintenance is needed to ensure they are working as expected and haven’t experienced wear or damage. If a bearing fails, it can result in damaging the machine and expensive downtime for maintenance.

An average bearing will consist of an inner and outer casing, rolling elements, and a roller cage. The traditional way to perform fault detection is with the use of a vibration sensing unit. When placed on or around the target bearing, this instrument will sample vibration data and display a Fast Fourier Transform (FFT) for the key frequencies detected. This process requires an expert who can understand the characteristics of various bearing failure types.

An easier process to compare is calculating the key failure frequencies for each bearing. The calculations, which are shown below, where BPFO is the outer casing and BPFI is the inner casing, output a constant key frequency based on the bearing attributes and its rotational speed.

<img width="452" alt="Picture 1" src="https://github.com/user-attachments/assets/0919706f-3598-4577-b4a3-f664fb528684">

Through the development of machine learning models, it is becoming easier and more efficient to create a model that can classify a bearing fault from recorded bearing data. This process can provide users with a manner to detect early-stage bearing faults well before they become an issue.

## 1.2. Machine Learning Bearing Fault Detection – Case Study[1]

This case study utilizes the well-known bearing dataset “CWRU” which has been used extensively within other studies for bearing fault analysis. The case study steps through the processes required to prepare the dataset and train a machine learning model. The vibration dataset is preprocessed by dividing the vibrations into discrete samples and performing FFT analysis to bring the data into the frequency domain. The models used were mainly Neural Network architectures. The most effective models for identifying the bearing faults are:

- **Variational Autoencoders (VAE):** Identifies anomalies by reconstructing the normal vibration patterns.
- **Generative Adversarial Networks (GAN):** Generates synthetic fault data to enhance model training.
- **Convolutional Networks (CNN):** Analyzes vibration patterns for fault classification.

VAE and CNN performed well, identifying the fault types accurately. GAN was capable of improving data diversity but was difficult to tune.

## 2.1. What are Digital Twins?

Digital Twins are virtual models of physical machines or systems that respond in real-time based on data input sampled from their physical counterparts. They can be applied to any process where an input condition results in a change in behavior. The main desirable use of a digital twin is that it can simulate potential system faults without them physically occurring. This allows users to mitigate these issues before they actually happen. This can be achieved by training algorithms to monitor the behavioral trends of the system. With growing advancements in the field of Internet of Things (IoT) and Artificial Intelligence (AI), digital twins are able to react to incoming data faster and with higher accuracy.

![Picture 3](https://github.com/user-attachments/assets/1aeca8c9-9c8e-4715-ab78-71e2ba0f0794)

## 2.2. Assisted Fault Diagnosis - Case Study [2]

This case study is labeled “A Digital-Twin-Assisted Fault Diagnosis Using Deep Transfer Learning.” Within the study, a digital twin for a production line is simulated and provided with live data from the physical twin. PLCs are used to aggregate and transfer the data into the virtual world. The conditional response for both twins was then piped through diagnosis models to interpret whether a fault has occurred or not. In the analysis, fault detection accuracies were compared for when the digital twin did help (98%) and for when it didn’t help (74%). This clearly indicates a benefit to utilizing digital twins in a system.

## 3.1. Why Use Synthetic Data?

When creating machine learning models and performing data analysis tasks, the key thing that’s required is the data. In many cases, when sampling data from the real world, it can be difficult and nearly impossible to aggregate data for every possible condition. This is especially true for failure events within machinery. These events could occur very rarely but have catastrophic outcomes if they do occur. Solutions using machine learning can allow for the generation of synthetic data that is highly accurate to its real-world comparison. The most common ML approach for generating synthetic data is the Variational Autoencoder, which efficiently learns key behaviors within datasets.

## 3.2. Retinal Image Synthesis - Case Study [3]

This case study explores the need for data synthesis within the medical sector. When assessing an eye for glaucoma, machine learning algorithms have shown the possibility to perform well. The main issue is that medical datasets for glaucoma are very limited. The study goes on to train VAE and GAN models to produce synthetic images, which are then used within classification models. Trained practitioners were tested to try and identify which images were synthetic, and a high percentage of them could not distinguish the images.
