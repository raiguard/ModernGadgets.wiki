A common issue lots of people may have is that Disks Meter doesn't report any reads/writes, and shows the R/W time to be 100%, constantly, for all connected disks. This is caused by a corruption in the PerfMon database, and is quite easy to fix.

First, open Command Prompt or PowerShell as administrator. Type in the following, in order:

    cd c:\windows\system32
    lodctr /R
    cd c:\windows\sysWOW64
    lodctr /R

You should then see `Info: Successfully rebuilt performance counter setting from system backup store`

Overall, it should look like this:

![](https://github.com/raiguard/ModernGadgets/blob/master/docs/disks-meter-troubleshooting-powershell.png)

If either of the `lodctr /R` commands throw an error, simply do it again and it should work the second time around.

Once you've done this, refresh (middle-click) Disks Meter, and everything should be working! If it doesn't work right away, try rebooting your PC.