_**This is a copy of Dortaia's [Fixing power management guide](https://dortania.github.io/OpenCore-Post-Install/universal/pm.html) but with specific values to enter. Go over there for advanced tuning.**_

**I did not put this into the [Post-Install guide](https://github.com/TheNewEraBrad/Dell-Inspiron-14-5490-OpenCore/wiki/Post-Install) because it's too large to fit.**

---------------------------------------
Verify that X86PlatformPlugin is loaded
---------------------------------------

So before we can fine tune power management to our liking, we need to first make sure Apple's XCPM core is loaded. Note that this is supported only on Haswell and newer. But that shouldn't be an issue because this laptop is Comet Lake.  

To start, grab [IOReg](https://github.com/khronokernel/IORegistryClone/blob/master/ioreg-302.zip) and search for `AppleACPICPU`.  

>**Warning! Clear the search box after searching to view the child items below.**

X86PlatformPlugin Loaded:  
![image](https://user-images.githubusercontent.com/79068208/156283825-b34dff12-a8e5-4c2d-aeaa-de36ac4b101c.png)

X86PlatformPlugin NOT loaded:  
![image](https://user-images.githubusercontent.com/79068208/156283937-3885be23-dc08-4a50-a446-0fe095634aa3.png)

As you can see from the top image, we have the X86PlatformPlugin attached meaning Apple's CPU Power Management Drivers are doing their thing. (Note the CPU's name does not matter, CPU names come in many variations such as CP00, CPU0, PR00, etc. What matters is that `AppleACPICPU` attaches to it). If you get something like to the bottom image, then there's likely an issue. Make sure to check the following:  

SSDT-PLUG.aml is both present and enabled in your config.plist and EFI/OC/ACPI  

SSDT-PLUG is set to the first thread of your CPU, you can check in IOReg by selecting the first CPU listed (CP00 for our example) and make sure you have this in the properties:  
``` plugin-type | Number | 0x1 ```

---------------
Using CPUFriend
---------------

First, we need a couple things:
* X86PlatformPlugin Loaded  
* [CPUFriend Kext](https://github.com/acidanthera/CPUFriend/releases).  
> Make sure you add the kext to your EFI\OC\Kexts and in your `config.plist`! (In [ProperTree](https://github.com/corpnewt/ProperTree), use ⌘+R to add kexts automatically.) (⌘ is the Windows Key).
* [CPUFriendFriend Script.](https://github.com/corpnewt/CPUFriendFriend)

-----------------------
LFM: Low Frequency Mode
-----------------------

Run the CPUFriendFriend.command file.  
![image](https://user-images.githubusercontent.com/79068208/156285074-411a1ca3-ac7a-4d3b-86ac-4372b64e72c3.png)  
This screen is the LFM Frequency Mode setter. LFM is the lowest speed the CPU will run at. Here, you wanna type in `08` for 800MHz.  

----------------------------------
EPP: Energy Performance Preference
----------------------------------

![image](https://user-images.githubusercontent.com/79068208/156285517-773843a5-28e1-4e33-a750-52cbf7addc26.png)  

Next up is the Energy Performance Preference, EPP. This tells macOS how fast to turbo up the CPU to its full clock. 00 will tell macOS to let the CPU go as fast as it can as quickly as it can while FF will tell macOS to take things slowly and let the CPU ramp up over a much longer period of time. Depending on what you're doing and the cooling on your machine, you may want to set something in the middle. Below chart can help out a bit: (I set `7F` for Balance Performance but most would want `80` or `90`.)

> 0x00-0x3F 	Max Performance  
> 0x40-0x7F 	Balance performance  
> 0x80-0xBF 	Balance power  
> 0xC0-0xFF 	Max Power Saving  

----------------
Performance Bias
----------------

![image](https://user-images.githubusercontent.com/79068208/156285620-a09ea821-b9fd-47d6-83f7-806eed84b602.png)
This final entry is to help macOS out what kind of overall performance you'd like from your CPU. The general recommendation depends on your exact setup, and experimenting does help figure out what's best for you. (Personally I set `05` here but you do you.)

-----------
Cleaning up
-----------

![image](https://user-images.githubusercontent.com/79068208/156285773-90c66800-a73d-4df6-994b-8d2cadfcd069.png)  
![image](https://user-images.githubusercontent.com/79068208/156285791-8238c236-0175-4973-afce-29a292958241.png)  

Once you're finished, you'll be provided with a `CPUFriendDataProvider.kext` and `ssdt_data.aml`. Which you choose is your preference but I recommend the kext variant to avoid any headaches with data injection into Windows and Linux.  

Now that you're done, you can install the Kext into `EFI\OC\Kexts`.  
* `ssdt_data.aml` users should add the SSDT to `EFI\OC\ACPI`.  

After you add the kexts, open ProperTree and press ⌘+R to add all Kexts to `config.plist`.

> If you do choose to use `ssdt_data.aml`, note that `SSDT-PLUG` is no longer needed. However the setup for this SSDT is broken on HEDT platforms like X99 and X299, so we highly recommend `SSDT-PLUG` with `CPUFriendDataProvider.kext` instead.  