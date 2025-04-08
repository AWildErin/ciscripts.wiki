The Steam module handles various calls to the SteamAPI and SteamCMD. 

## Requirements
- [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)
- [SteamCMD-2FA](https://github.com/awilderin/steamcmd-2fa)
    - This generates Steam Guard codes in a headless environment via the CLI. As such, this means it is less secure as you need to extract the Steam Guard seed, 
    meaning anybody with the seed can generate codes and access your account! It is **highly recommended** you use a separate account for this, which is added to your Steamworks org with specifically only Publish permissions.

## Usage

### SteamCMD
To authenticate with SteamCMD, you only need to run once.
```py
steam = ci.SteamCMD(steam_user, steam_pass, steam_seed)
```