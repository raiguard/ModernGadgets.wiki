Welcome to ModernGadgets! This short tutorial will guide you through setting up HWiNFO for your system. HWiNFO is a free, highly flexible system monitoring tool, which ModernGadgets utilizes to gather CPU temperatures and GPU information. If you have not already done so, click [here](https://www.hwinfo.com/download.php) to download it.

## Configuring HWiNFO
Once HWiNFO is installed, run it and click _settings_ in the welcome dialog. Configure your options as shown below. Pay extra attention to the highlighted options - they're very important!

![](https://github.com/iamanai/ModernGadgets/blob/master/docs/hwinfo3.jpg)

Once this is done, click _ok_, then click _run_ to run the program. If you configured it as per the above image, HWiNFO will automatically start every time you log in. Please keep in mind that Rainmeter might load before HWiNFO, so don't fret if your gadgets display HWiNFO connection errors when you first log in. They will refresh automatically once HWiNFO is up and running.

## Configuring the HWiNFO Plugin
Now comes the hard part: Configuring the HWiNFO Rainmeter Plugin to get the correct sensor readings from HWiNFO itself. HWiNFO's Rainmeter plugin uses hexadecimal sensor IDs to determine which sensors it needs to get data from. The default sensor IDs that come stock with ModernGadgets are set to work on my (the developer's) system. However, every PC is different, so these values will not work for everyone. If you see negative numbers in your gadgets, that's a sign that you need to reconfigure the IDs for your system.

First, here's an overview of the tools you will be using:

**HWiNFO Configuration Tool:** To access this tool, click the wrench icon on any of the gadgets, and click _HWiNFO Config Tool_. Here is where you will enter Sensor IDs. 

**HWiNFO Shared Memory Viewer:** This tool is accessed by clicking the HWiNFO logo in the configuration tool. This application shows you a list of all HWiNFO sensors, and by clicking on them, gives you the necessary values that you will be typing in the configuration tool.
