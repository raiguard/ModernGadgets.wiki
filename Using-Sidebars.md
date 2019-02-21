Sidebars allow you to designate an area of your screen that will be reserved for the gadgets, meaning that maximizing a window will not cover them. You can define up to 2 Sidebars, which can be placed on either side of a monitor, or even on two different monitors!

### A Note about Changing Settings
To prevent maximized windows from covering the Sidebars, ModernGadgets has to change your screen's work area. There are several things in Windows that will cause the work area to be reset:
1. Locking your user (i.e putting your PC to sleep, switching users, etc. - anything that causes the lock screen to come up)
2. Fullscreening an application (dedicated fullscreen, not borderless windowed)
3. Changing any screen position or resolution settings

If any of these things happen, your sidebars will become covered by maximized windows, and the sidebar's mask will always show. To fix this, you mush refresh Rainmeter by right-clicking on Rainmeter's system tray icon, and clicking `Refresh All`.

### Configuring Sidebars
To configure a sidebar, all you need to do is click the `Setup Sidebar` button. This will open a separate interface that will contain the changeable settings, as well as open a preview of where the sidebar will be placed:

![](https://github.com/raiguard/ModernGadgets/blob/master/Wiki/using-sidebars-1.png)

There are two preview modes: `Placement Preview` and `Visual Preview`. The Placement preview is meant to keep the sidebar as visible as possible, so you can find it if you have several monitors. It should be visible on any color of background. If you switch to `Visual Preview`, the preview will represent what the mask will look like when it's actually enabled.

Following is an overview of each setting:

**Placement Settings**  
`Monitor #`: The monitor on which the sidebar will be placed.  
`Alignment`: The side of the monitor that the sidebar will be anchored to.  
`Columns`: The number of columns of gadgets that you will be able to fit in the sidebar. For example, if you set it to `2`, you will be able to place two gadgets side-by-side within the sidebar area.  

**Visual Settings**  
`Mask Type`: This controls the 'style' of mask that will be used. Please note that certain options are only available on certain Windows versions.  
`Mask Color`: The color of the mask.  
`Mask Transparency`: How opaque/transparent the mask is. Setting this to 255 will completely hide your desktop background.

Once you have configured your sidebar, click the `Apply Changes` button. This will completely refresh Rainmeter, apply the new desktop work area, and enable the maximized window detection meters. Depending on how many gadgets or other Rainmeter skins you have open at the time, this may take a few seconds.

### Final Remarks
Along with the work area being reset, there is another technical flaw with sidebars: they cannot automatically adjust if you change the `scale` setting. If you change the gadget scale factor, you will need to click `Edit Sidebar` and click `Apply Changes` again to apply the new scale to the desktop work area.