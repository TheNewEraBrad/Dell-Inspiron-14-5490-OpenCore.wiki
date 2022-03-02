So you installed macOS, and you want to know what to do next with your hack. If so, this article is for you!  

--------------------
Boot from main drive
--------------------

=> Download [MountEFI](https://github.com/corpnewt/MountEFI).  
=> Unzip MountEFI and run the `.command` file.  
![image](https://user-images.githubusercontent.com/79068208/156102817-08c0fdde-f5e1-47da-931b-de8cec7b961b.png)  
=> Mount your disk's EFI partition.  
![image](https://user-images.githubusercontent.com/79068208/156102964-ac0b301c-728c-4016-ba45-b37085beb5e7.png)  
![image](https://user-images.githubusercontent.com/79068208/156102986-92fc5001-bcbc-41a4-8604-7114f27aea89.png)  
=> Enter your password to mount the disk.
![image](https://user-images.githubusercontent.com/79068208/156103110-041dd5df-6f80-401b-addf-ea85e54f4760.png)  
=> Quit MountEFI.  
![image](https://user-images.githubusercontent.com/79068208/156103211-d428fbc8-37f1-458d-8ce4-ee81a00e8be5.png)  
=> Double-check in Finder if the EFI was mounted.  
![image](https://user-images.githubusercontent.com/79068208/156103390-57af2489-33b2-4291-873c-b746e2022b3a.png)  
=> Copy over the EFI from your USB to the EFI partition.  
=> Eject the EFI partition and reboot.  
=> Enjoy!

------------------
Notes for MountEFI
------------------

Sometimes you will see items like:

> macOS SSD

> macOS SSD - Data

That is because Apple split the volume into User data and System data.

> Kinda like some Linux & BSD distros splitting /home and the other folders.