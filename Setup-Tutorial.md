**THIS ARTICLE IS A WORK-IN-PROGRESS.**

Welcome to ModernGadgets! This short tutorial will guide you through setting up HWiNFO for your system. HWiNFO is a free, highly flexible system monitoring tool, which ModernGadgets utilizes to gather CPU temperatures and GPU information. If you have not already done so, click [here](https://www.hwinfo.com/download.php) to download it.

## Configuring HWiNFO
Once HWiNFO is installed, run it and click _settings_ in the welcome dialog. Configure your options as shown below. Pay extra attention to the highlighted options - they're very important!

![](https://github.com/iamanai/ModernGadgets/blob/master/docs/hwinfo3.jpg)

Once this is done, click _ok_, then click _run_ to run the program. If you configured it as per the above image, HWiNFO will automatically start every time you log in. Please keep in mind that Rainmeter might load before HWiNFO, so don't fret if your gadgets display HWiNFO connection errors when you first log in. They will refresh automatically once HWiNFO is up and running.

## Configuring the HWiNFO Plugin
Now comes the hard part: Configuring the HWiNFO Rainmeter Plugin to get the correct sensor readings from HWiNFO itself. HWiNFO's Rainmeter plugin uses hexadecimal sensor IDs to determine which sensors it needs to get data from. The default sensor IDs that come stock with ModernGadgets are set to work on my (the developer's) system. However, every PC is different, so these values will not work for everyone. If you see lots of zeros or completely ridiculous numbers (i.e. your CPU temperature is 3400 degrees), that's a sign that you need to reconfigure the values.

### Before you Begin
First, here's an overview of the tools you will be using:

**HWiNFO Configuration Tool:** To access this tool, click the wrench icon on any of the gadgets, and click _HWiNFO Config Tool_. Here is where you will enter Sensor IDs. 

**HWiNFO Shared Memory Viewer:** This tool is accessed by clicking the HWiNFO logo in the configuration tool. This application shows you a list of all HWiNFO sensors, and by clicking on them, gives you the necessary values that you will be typing in the configuration tool.

**HWiNFO Sensors Window:** This is optional. Shows the same list as the SMV, but will update live with new values every second. You may cross-compare this list with the gadgets to check that you entered the correct values. To access it, right-click on the HWiNFO icon on your taskbar, and click _sensors_.

Some other notes to keep in mind:

- In computer language, numbered lists start with 0 instead of 1. What this means is that what is labeled as "Core 0" in HWiNFO corresponds to "Core 1" in CPU Meter. Please keep this in mind when configuring IDs.
- Your PC may not have all the sensors required for ModernGadgets. If you do not have a specific sensor (i.e. CPU Fan Speed), you can disable that part of the gadget in the gadget's config skin.
- On most laptops, the GPU fan sensor is kept under the motherboard group. There are instructions for handling this in the HWINFO Config Tool.

### An Example
For this example, we will be configuring the GPU temperature for GPU meter. Navigate to the GPU Meter section of the config tool, and open the Shared Memory Viewer.

In the SMV, you will see many sensor groups. These groups all have a unique "sensor ID" that correlates to them. Find your GPU in the list of groups and click the + button to expand the group. In this group, you will find a sensor reading something akin to "GPU Temperature" (it could be slightly different depending on your system). Find this value, and click on it.

Now you will see the following:

_TODO | IMAGE: SMV EXAMPLE 1_

In the configuration tool, you will find "Sensor ID" and "Sensor Instance" boxes. These values will be used for every reading in this group. Copy/paste the sensor ID value in the SMV into the sensor ID box in the config skin, then hit enter. This will input the new value and save it to ModernGadgets' global settings file. Do the same for the sensor instance.

Now, every reading in the GPU group will have a different "entry ID" that you will want to copy from the SMV into the config skin. Copy the entry ID for GPU temperature in the SMV, and paste it into the "GPU Temp." box in the config tool. Once this is done, click the refresh icon in the SMV to refresh GPU meter. If you did things correctly, it should now be displaying the correct GPU temperature (you might want to use the sensors window to cross-compare, if you want to be sure).

Continue copying the entry IDs from the SMV into their respective places in the config skin. Once you have finished, hit refresh again, and GPU Meter should be working!

If, after doing this, you are still seeing incorrect values or error messages, double-check that you configured HWiNFO's settings as described above. If you're still having problems, make sure you have correctly input every sensor ID, sensor instance, and entry ID you need. If all else fails, ask for help!

### CPU Meter Auto-Filled IDs
CPU Meter deals with many threads, up to 20. Because of this, for the core temperature and clock speed values, you will only copy the value for core 0, and a small LUA script will automatically set the values for all cores. If you find that this doesn't work correctly, you can manually edit those values by navigating to ModernGadgets' settings directory (Skins\ModernGadgets\@Resources\Settings) and editing 'GlobalSettings.inc'.

## Wrapping Up
This guide was meant to introduce you to configuring the HWiNFO plugin. If you have any further queries, please don't hesitate to ask! Making an issue on ModernGadgets' GitHub would be preferred, but you can also comment on ModernGadgets' DeviantArt post or Rainmeter Forums post.

Thank you for using ModernGadgets!