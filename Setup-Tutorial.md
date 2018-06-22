This guide will give you a rundown on how to configure HWiNFO for use with ModernGadgets. HWiNFO is a free, highly flexible system monitoring tool, which ModernGadgets utilizes to gather CPU temperatures and GPU information. If you have not already done so, click [here](https://www.hwinfo.com/download.php) to download it.

## Configuring HWiNFO
Once HWiNFO is installed, run it and click `Settings` in the welcome dialog. Configure your options as shown below. Pay extra attention to the highlighted options - they're very important!

![](https://github.com/raiguard/ModernGadgets/blob/master/Wiki/hwinfo3.jpg)

Once this is done, click `Ok`, then click `Run` to run the program. If you configured it as per the above image, HWiNFO will automatically start every time you log in. Please keep in mind that Rainmeter might load before HWiNFO, so don't fret if your gadgets display HWiNFO connection errors when you first log in. They will refresh automatically once HWiNFO is up and running.

## Configuring the HWiNFO Plugin
Now comes the hard part: Configuring the HWiNFO Rainmeter Plugin to get the correct sensor readings from HWiNFO itself. HWiNFO's Rainmeter plugin uses hexadecimal sensor IDs to determine which sensors it needs to get data from. The default sensor IDs that come stock with ModernGadgets are set to work on my (the developer's) system. However, every PC is different, so these values will not work for everyone. If you see lots of zeros or completely ridiculous numbers (i.e. your CPU temperature is 3400 degrees), that's a sign that you need to reconfigure the values.

### Before you Begin
First, here's an overview of the tools you will be using:

**HWiNFO Configuration Tool:** To access this tool, click the wrench icon on any of the gadgets, and click `HWiNFO Config Tool`. Here is where you will enter Sensor IDs. 

**HWiNFO Shared Memory Viewer:** This tool is accessed by clicking the HWiNFO logo in the configuration tool. This application shows you a list of all HWiNFO sensors, and by clicking on them, gives you the necessary values that you will be typing in the configuration tool.

**HWiNFO Sensors Window:** This is optional. Shows the same list as the SMV, but will update live with new values every second. You may cross-compare this list with the gadgets to check that you entered the correct values. To access it, right-click on the HWiNFO icon on your taskbar, and click `Sensors`.

Some other notes to keep in mind:

- In computer language, numbered lists start with 0 instead of 1. What this means is that what is labeled as _Core 0_ in HWiNFO corresponds to _Core 1_ in CPU Meter. Please keep this in mind when configuring IDs.
- Your PC may not have all the sensors required for ModernGadgets. If you do not have a specific sensor (i.e. CPU Fan Speed), you can disable that part of the gadget in the gadget's config skin.
- On most laptops, the GPU fan sensor is kept under the motherboard group. There are instructions for handling this in the HWINFO Config Tool.

### An Example
For this example, we will be configuring the GPU temperature for GPU meter. Navigate to the GPU Meter section of the config tool, and open the Shared Memory Viewer.

In the SMV, you will see many sensor groups. These groups all have a unique _Sensor ID_ that correlates to them. Find your GPU in the list of groups and click the `+` button to expand the group. In this group, you will find a sensor reading something akin to _GPU Temperature_ (the name could be slightly different depending on your system). Find this value, and click on it.

Now you will see the following:

![](https://github.com/raiguard/ModernGadgets/blob/master/Wiki/hwinfo4.png)

In the configuration tool, you will find _Sensor ID_ and _Sensor Instance_ boxes. These values will be used for every reading in this group. Copy/paste the _Sensor ID_ value in the SMV into the _Sensor ID_ box in the config skin, then hit enter. This will input the new value and save it to ModernGadgets' global settings file. Do the same for the sensor instance.

Now, every reading in the GPU group will have a different _Entry ID_ that you will want to copy from the SMV into the config skin. Copy the entry ID for GPU temperature in the SMV, and paste it into the _GPU Temp._ box in the config tool. Once this is done, click the refresh icon in the config tool to refresh GPU meter. If you did things correctly, it should now be displaying the correct GPU temperature (you might want to use the sensors window to cross-compare, if you want to be sure).

Continue copying the entry IDs from the SMV into their respective places in the config skin. Once you have finished, hit refresh again, and GPU Meter should be working!

### CPU Meter Cores ###
CPU Meter supports any number of threads up to 32 depending on what CPU you have. Because of this, you will need to input a separate entry ID for every physical core. However, even if you have 32 threads, the CPU only has 16 actual cores, so there are only 16 values for you to enter (0-15). If you have an eight-thread CPU with four cores, you will only need to input values for cores 0-3 in the config tool. Please keep this in mind when configuring.

## Troubleshooting
HWiNFO has a vast multitude of sensors, and sometimes those sensors can change without warning. I myself have had my GPU sensor instance change 3 times since I started using HWiNFO. If the gadgets begin displaying zeros or values that don't make sense, go through the configuration process again to make sure nothing has changed.

If it is still not working, double-check that you have configured HWiNFO itself as described above, and make sure it is actually running.

Beyond this point, if you are still having issues, it would be a good idea to submit an issue to ModernGadgets' GitHub. Some helpful information you could attach is a copy of the HWiNFO SMV dump file. To create a dump, right-click on the SMV's title bar and click `About`. You will see a button to create a dump. Once you click it, the dump will be created and it will open the folder it's contained in automatically.

Another file you should include is the global settings file, which can be found in ModernGadgets' settings directory: `Skins\ModernGadgets\@Resources\Settings\GlobalSettings.inc`. Including these two files will significantly increase your chances of getting your problem solved.
