WFCServerSwitcher, forked from sudomemoDNS v1.2


### This server will allow a user to rapidly switch between replacement Nintendo/Flipnote servers, without the need to enter Settings every time they wish to change the server. Also allows you to connect when your Internet Service Provider restricts your ability to use custom DNS.

Currently supported servers:
- Wiimmfi / Kaeru
- RexiMemo
- Harmony
- Sudomemo

## Setup

The setup process does not differ from what is shown at https://flipnot.es/setup except for the values to enter in your custom DNS settings.

First, make sure that your console is connected to the same network as this computer.

If you have any issues, please contact me at @acrust on Discord.

## Running on Windows:

Run the .exe provided in this release. You may have to click past a warning from Windows SmartScreen (as it sometimes turns its nose up at applications bundled by PyInstaller) or your firewall (as it needs to listen for DNS requests).

## Running on anything else:

Required packages are installable with the following command:

    sudo python3 -m pip install -r requirements.txt

Required Python version: 3.12+, tested with 3.13

    sudo python3 WFCServerSwitcher.py

Note: `python3` is assumed to be the name of your python binary, if it is not then it will need to be substituted with the name and/or path of your binary.

## Building on Windows

- Install Python 3.12+ (preferably 3.13). Make sure to install the x86 version for 32 bit targets. 

- Install all requirements via the following command as an administrator

```
python -m pip install -r requirements.txt nuitka zstandard
```

- Run the following (answer yes to any prompts):

```shell
python -m nuitka --standalone --onefile -o WFCServerSwitcher.exe WFCServerSwitcher.py
```

- Run `WFCServerSwitcher.exe`
