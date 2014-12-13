Two files are needed for a 3DS homebrew to be run with hbmenu: a .3dsx file and a .smdh file.

You can send those files on your console in many ways:

## Using a micro/SD card reader

- Place the memory card in the card reader, and plug it to your computer
- USe your file explorer to place the homebrew files in the "3ds" folder of your SD / microSD card.
- Place the memory card in the console and launch it as usual (Cubic Ninja > Create > QR code > hbmenu).

Feel free organize your homebrews into subfolders.

## Using the New 3DS's PC sync app

If you have a New Nintendo 3DS and a PC under Windows 7 or 8:

- Connect your PC and New 3DS to the same local network.
- Start "microSD management" in the settings apnel of your New 3DS.
- Use your file explorer to get in "local network", then in your 3DS.
- Place your files in the 3DS folder (or in subfolders).
- Quit the app and launch your homebrews as usual.

## FTP upload

- Connect your PC and 3DS to the same local network:
- Start hbmenu.
- Start the ftPONY homebrew
- Note the IP and port displayed on the upper screen (for example: "IP: 192.168.0.128 port 5000")
- Connect to the 3DS using an FTP Client on your desktop, using an anonymous connection (Leave login details blank, or find your FTP Client's 'Anonymous connection' option)
- You should now see your SD / microSD card's filesystem and be able to drag & drop files and folders in the "3ds" folder of your card.
- Press B to quit ftPONY and launch your new apps.

(if ftPONY fails, you can use [ftBRONY](https://github.com/mtheall/ftbrony) instead)

<img src="http://img.ctrlv.in/img/14/11/22/54709afe2f047.png" width=700>


## Temporary test with Netcat

When you're working on your homebrew projects, 

If you're on Linux, install netcat normally. If you're on Windows, download [Netcat for Windows](http://joncraton.org/blog/46/netcat-for-windows/) and place nc.exe in the homebrew's folder.

1. Download the latest version of [hbmenu](https://github.com/smealum/3ds_hb_menu), build it and install it on your SD card.
2. Start hbmenu
3. Press the Y button
4. On your PC open a terminal (or command promt when using Windows)
5. Browse to the directory your .3dsx file is located in.
6. use the command: ````cat name.3dsx | nc ip 9000```` Where you replace "name.3dsx" with your .3dsx file and ip with the IP displayed on the bottom screen.
7. After a little moment (depending on the size of your .3dsx file) it will automatically boot your homebrew.

Note: This is only useful for testing as the file won't stay on the 3DS after it is closed.