To ensure that both of the robot's [Yost Labs’ 3-Space](https://yostlabs.com/3-space-sensors/) Inertial Measurement Units (IMU's) return accurate sensor readings, they must be calibrated occasionally. Additionally, if running the robot in a new setting (with potentially different magnetic field strengths), it may be a good idea to recalibrate the IMUs. 

## Downloads

Before continuing with the calibration, download the _free_ [Yost Labs 3-Space Sensor Software Suite](https://yostlabs.com/yost-labs-3-space-sensor-software-suite/), which is available for both Mac OSX and Windows (No Linux :-/).

## Calibration

The calibration process for both IMU's is exactly the same. As such, I will cover the process for one IMU and then you can repeat the process for the second.

1. Connect the IMU to your computer via micro USB cable
2. Launch the _3-Space Suite_ application (download above)
3. Select the appropriate **COM Port** and click **Connect**. The GUI should now show a visual of your IMU's orientation. Don't worry if the orientation is noisy or inaccurate, we haven't calibrated yet!
4. Download [this settings file](https://drive.google.com/open?id=1UtDpzqVj743tRmqw6XneC6PSANWwqp5O) from the IGVC Google Drive.
5. Click the **Sensors** tab and select **Load Settings From File**. Select the file that you downloaded in the previous step. To view the settings, click the **Sensors** tab, click **Settings**, and select **Advanced**. Your settings should now look like this:
<p align="center">
<a href="https://ibb.co/5Gb9bt8"><img src="https://i.ibb.co/2WG6Gmt/Screen-Shot-2019-03-27-at-11-14-45-AM.png" alt="Screen-Shot-2019-03-27-at-11-14-45-AM" border="0"></a>
</p>