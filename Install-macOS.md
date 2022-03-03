**_Credits to Dortania for the images. Go visit their site for in-depth info._**

Okay, so you're sitting at this Github Wiki going

`Alright, how do you install macOS, get to the point!`

So here's what you do.

------------------------
Instructions for Windows
------------------------

Step 1: Download [Rufus.](https://rufus.ie)  
Step 2: Select your flash drive. (Usually named Generic USB Media or something along those lines).  

> USB Name doesn't matter much.

![image](https://user-images.githubusercontent.com/79068208/156100382-ee41749c-c108-4932-9a38-87f42232a325.png)  
Step 3: Select non-bootable and select FAT32 as the file system.  

> Select GPT in `Partition Scheme` because the system is UEFI.

> DO NOT SELECT NTFS, macOS DOES NOT NATIVELY SUPPORT IT.

![image](https://user-images.githubusercontent.com/79068208/156100934-bb3ff7a5-adda-4e73-9c71-48eb54987ee1.png)  
Step 4: Hit start and let it format.  
![image](https://user-images.githubusercontent.com/79068208/156101000-3810566e-6a35-49c6-baf9-48e72d6f135e.png)  
Step 5: Remove the *.ico and *.bat files.  
Step 6a: Create a folder called `com.apple.recovery.boot`.  
Step 6b: Copy a [Downloaded macOS RecoveryImage](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/winblows-install.html#downloading-macos) to the `com.apple.recovery.boot` folder.  

> You might get BaseSystem files instead of RecoveryImage files. Both do the pretty much the same thing anyway so it doesn't matter.

Step 6c: Copy over the downloaded EFI to the USB.  
![image](https://user-images.githubusercontent.com/79068208/156101254-1bb0e398-d81e-4f21-86bd-c0b9b41c5654.png)  
Step 7: Reboot your laptop and hit `<F12>`.    
Step 8a: Select your USB Drive in the UEFI boot tool. (Usually named `UEFI USB Device`)  

> Again, USB Name doesn't matter.

Step 8b: Press `<Space Bar>` for all available OpenCore boot options.  
Step 9: Select the boot entry on OpenCore (Whatever you named your partition).  
Step 10: Connect to WiFi in recovery.  

> If you don't have a supported WiFi card, you can use [HoRNDIS](https://joshuawise.com/horndis#available_versions) for Android USB Tethering. Or you can go look at the [Extras](https://github.com/TheNewEraBrad/Dell-Inspiron-14-5490-OpenCore/wiki/Install-macOS#extras) section for alternatives.

Step 11: Format your Mac drive and follow the on-screen instructions.  
![image](https://user-images.githubusercontent.com/79068208/156102163-d839ca3d-a4cb-45c4-b55c-6a8c4c244add.png)  

> Image is just an example. You will see "Install macOS 'whatever basesystem you downloaded'" instead.

Step 12: Enjoy!  

----------------------
Instructions for macOS
----------------------

Step 1: Download macOS from the App Store.

![image](https://user-images.githubusercontent.com/79068208/156298370-f0ab1ed2-9674-4649-b902-9cb65ef99f22.png)

> If not available, use the Recovery method instead.

Step 2: Format your USB/microSD Card as `Mac OS Extended (Journaled)` with Disk Utility.

> You might wanna press ⌘+2 for this one.

![image](https://user-images.githubusercontent.com/79068208/156298583-0b162a98-a29d-462e-917f-f590118cdfc4.png)

![image](https://user-images.githubusercontent.com/79068208/156298613-496cd5c6-10ea-47f2-a4ad-a479f2b8169b.png)

Step 3: Use the [createinstallmedia command](https://support.apple.com/en-us/HT201372) on the USB/microSD drive.

For Monterey, the command would be:  
`sudo /Applications/Install\ macOS\ Monterey.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume`.

Step 4: Mount the EFI folder of the USB/microSD Drive with [MountEFI.](https://github.com/corpnewt/MountEFI)  
Instructions on how to do so are [here.](https://github.com/TheNewEraBrad/Dell-Inspiron-14-5490-OpenCore/wiki/Post-Install#boot-from-main-drive)

Step 5: Paste the EFI folder into the ESP.

Step 6: Follow Step 7 and onwards from the [Windows Instructions.](https://github.com/TheNewEraBrad/Dell-Inspiron-14-5490-OpenCore/wiki/Install-macOS#instructions-for-windows)

------
Extras
------
Intel Wireless users should add [itlwm.kext](https://github.com/OpenIntelWireless/itlwm) for Wireless support. (Or you can use `AirportItlwm.kext` for recovery mode).  

If you encounter issues booting, refer to the [OC Troubleshooting](https://github.com/TheNewEraBrad/Dell-Inspiron-14-5490-OpenCore/wiki/OC-Troubleshooting) section.

> NOTE: I tested `AirportItlwm` for recovery and found it was really slow. I'd recommend [HoRNDIS](https://joshuawise.com/horndis#available_versions) with an Android for USB Tethering instead.

Instructions for Linux coming soon!