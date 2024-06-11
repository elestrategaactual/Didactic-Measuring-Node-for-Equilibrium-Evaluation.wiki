Welcome to the Didactic-Measuring-Node-for-Equilibrium-Evaluation wiki!

# Introduction

## Project Overview

The goal of this project is to develop a stand-alone measuring node for equilibrium evaluation, which can be integrated into various devices. This node employs the BMI270 and BMI150 sensors for acceleration, angular speed, and magnetic field measurements, and the Arduino Nano BLE 33 Rev2 for low-power operation and built-in data transmission. Additionally, a vision system is utilized to measure patient movements, allowing a comparison with the accelerometer data. A Windows application is developed in C# to facilitate easy use for therapists, the primary users of this system.

## Objectives

- **Develop software for motion monitoring using the BMI270 sensor.**
- **Improve acquisition cycle and optimize battery life.**
- **Develop software for data storage and transmission via BLE.**
- **Measure patient motion using a vision system and compare it with accelerometer data.**
- **Evaluate the performance of both solutions.**
- **Develop an easy-to-use Windows application for therapists.**

## Problem Definition

Therapy for children, particularly those with physical or developmental challenges, often requires repetitive and structured activities to improve motor skills, balance, and coordination. Traditional methods, while effective, can be monotonous and lack engagement, making it difficult for children to stay motivated and enthusiastic throughout their therapy sessions. This lack of engagement can lead to reduced effectiveness of the therapy, slower progress, and, in some cases, a complete aversion to the necessary exercises.

### Challenges in Traditional Therapy

1. **Monotony and Lack of Engagement:** Traditional therapy exercises can be repetitive and uninteresting, causing children to lose interest quickly. This disengagement can significantly hinder their progress and overall therapy outcomes.
2. **Limited Interaction and Feedback:** Standard therapy practices often lack interactive elements that provide real-time feedback to both the therapist and the child. This can make it difficult to adjust exercises in real-time to better suit the child's immediate needs.
3. **Difficulty in Monitoring Progress:** Monitoring a child's progress typically involves subjective assessments and manual record-keeping. This method is not only time-consuming but can also lead to inconsistencies and inaccuracies in tracking improvements.
4. **Limited Motivation:** Children may struggle to understand the importance of their therapy exercises and thus may not be motivated to perform them diligently. This lack of motivation can slow down their progress and reduce the overall effectiveness of the therapy.

### Need for an Innovative Solution

Given these challenges, there is a significant need for a device that can make therapy sessions more engaging, interactive, and efficient. The ideal solution would incorporate elements that make therapy fun and motivating for children while providing therapists with accurate, real-time data on the child's performance and progress.

### The Proposed Solution

The device we propose is designed specifically to address these issues by integrating advanced sensor technology with interactive software applications. This stand-alone measuring node aims to enhance therapy particularly engaging for children. This technological approach not only makes therapy sessions more enjoyable but also helps to keep children motivated and focused on their exercises.

## Hardware Selection

In selecting the hardware for this project, it was essential to balance performance, power consumption, and ease of integration. Two critical components were chosen: the BMI270 sensor and the Arduino Nano BLE 33. Each of these components offers unique advantages that align with the project's requirements for precision, efficiency, and simplicity.

### BMI270 Sensor

The BMI270 sensor was chosen for several key reasons:

- **High Precision:** The BMI270 provides accurate 3-axis accelerometer and gyroscope data, essential for detailed motion analysis.
- **Low Power Consumption:** It is designed for battery-operated applications, making it ideal for a portable, stand-alone node.
- **Integrated Features:** The sensor combines both accelerometer and gyroscope, reducing the complexity of the hardware setup and other high-level capabilities.

### Arduino Nano BLE 33

The Arduino Nano BLE 33 was selected for the following reasons:

- **Compact Size:** Its small form factor allows for easy integration into various devices, including wearable or portable systems.
- **nRF52840 MCU:** This microcontroller from Nordic Semiconductor is known for its ultra-low power consumption and robust performance, making it ideal for applications requiring long battery life and efficient processing.
- **Integrated IMU and Magnetometer:** The board comes with an integrated Inertial Measurement Unit (IMU) and a magnetometer connected to the I2C interface, reducing the need for additional hardware and simplifying the design.
- **Bluetooth Low Energy (BLE):** BLE is a power-efficient solution for wireless communication, crucial for maintaining the stand-alone nature of the node without compromising battery life. Using WiFi would significantly increase power consumption, making it impractical for this application.

By selecting these components, the project ensures high precision in motion sensing, extended battery life for portable applications, and simplified hardware integration.

## Actuators and Feedback Mechanisms

To provide feedback to the user during therapy sessions, the device includes the following actuators:

- **Vibration Motor:** This motor provides tactile feedback, vibrating to signal specific events or milestones during the therapy exercises. It helps engage the user by providing a physical sensation corresponding to their actions.
- **RGB LED:** The LED provides visual feedback by changing colors to indicate different states or achievements. It enhances the interactive experience, making the therapy sessions more engaging and visually appealing.
- **Buzzer:** The buzzer provides auditory feedback, emitting sounds to signal specific events, warnings, or achievements. This multi-sensory approach helps keep the user engaged and informed during therapy sessions.

## Physical Interface

The physical interface of the device is designed to be user-friendly and functional, incorporating three push buttons for essential controls:

- **Connection Button:** This button enables the connection between the device and the Windows application via Bluetooth. It ensures a seamless start to the therapy session by establishing the necessary communication link.
- **Alarm Button:** This button activates an alarm to call for support or assistance. It is an important safety feature, allowing users to quickly alert supervisors or caregivers if needed.
- **Mute Button:** This button disables the sound and vibration features for patients who feel uncomfortable with auditory or tactile feedback. It provides flexibility in the user experience, catering to individual preferences and sensitivities.

