# ABR_image_transport_tfg wiki!

### Index

* #### [Introduction](https://github.com/agutig/ABR_image_transport_tfg/wiki#abr_image_transport_tfg-wiki)
* #### [ABR Logic](https://github.com/agutig/ABR_image_transport_tfg/wiki/ABR-Logic)
* #### [Benchmarks](https://github.com/agutig/ABR_image_transport_tfg/wiki/Benchmarks)
> ##### 1. [Predictor's Benchmarks](https://github.com/agutig/ABR_image_transport_tfg/wiki/Predictor-Tests)
> ##### 2. [Complete algorithm Benchmark](https://github.com/agutig/ABR_image_transport_tfg/wiki/Complete-algorithm-benchmark)
> ##### 3. [Comparison against Theora (Humble)](https://github.com/agutig/ABR_image_transport_tfg/wiki/Comparison-with-Theora-%28Humble%29)

_______________________________________________________________________________________________________________________________________
In this wiki you will find a completly overview of ABR systems for robotics until today (24/12/24).

An Adaptive Bitrate (ABR) system dynamically adjusts the bitrate and resolution of video streams in real-time based on network conditions. By monitoring the transmition, it selects the most suitable bitrate from a predefined "bitrate ladder" to ensure smooth and reliable transmission. This approach guarantees optimal video quality tailored to the current network environment.

This project addresses the challenges of video transmission in ROS 2 by implementing an ABR system for the image_transport package (ROS 2 Humble). The goal is to enhance video streaming performance, ensuring optimal quality and stability in real-time scenarios, even under challenging network conditions (Ex: radiofrequency). This makes it ideal for teleoperated robots.

Since ROS 2 is a network based system and video content consumes a big amount of bandwith, with ABR you can achieve:

* Network adaptation to phisical conditions
* Longer operative distances
* Better resources management
* Others


