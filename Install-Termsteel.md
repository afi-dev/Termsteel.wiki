![termsteel_banner.png](https://raw.githubusercontent.com/afi-dev/Termsteel/main/.github/assets/termsteel_banner.png)


# Install Termsteel

## Pre-installation Note
- Termsteel requires a minimum of **`1GB`** of RAM to function properly.

- You will need python `3.0` or `higher`

### List of available installations

* [**Windows**](#user-content-windows-wsl2)

---

# Windows (WSL2)

**⚠️ Important Note** : Termsteel does not work natively on windows but can still be installed on Windows using WSL

## Requirements 

- Make sure you have a machine that supports `virtualisation`

- Make sure you have WSL `enabled` on your Windows.

- Make sure you have `Windows 10` versions `2004` and `later` (build 19041 and later) or `Windows 11`

## List of instructions for installing termsteel

1. Install a `subsystem` of your choice like `debian` or `ubuntu` to install Termsteel in the `Microsoft Store` and install it on your Windows

![Install Debian WSL](https://i.imgur.com/sGe2PTk.png)

2. Choose a `username` and a `password` and `update & upgrade your subsystem` using

```
sudo apt-get update && sudo apt-get upgrade && sudo apt-get full-upgrade
```

![Debian WSL](https://i.imgur.com/MAa1zsd.png)

3. Install curl using

```
apt-get install curl
```

4. Run Termsteel installer using 
```
curl -sSL https://raw.githubusercontent.com/afi-dev/Termsteel/main/installer.sh | sudo bash
```

### You should have :

![Termsteel Installer](https://i.imgur.com/wFM36cX.png) 

5. Click on `Install Termsteel` 

### If you get popups that ask you to install certain things needed for installation, just `accept` and it will install the necessary dependencies for the installation of termsteel

![Python needed](https://i.imgur.com/agKkkkW.png)
![Python needed](https://i.imgur.com/XAJpsDj.png)

6. Select `latest version` of Termsteel or the `version you like`

![Select a Termsteel version](https://i.imgur.com/ZKQOdsO.png)

7. Accept `MIT License` and `EULA Agreements`

![Accept MIT Licensing](https://i.imgur.com/YuG7wG9.png)
![Accept EULA Agreements](https://i.imgur.com/kfVV32a.png)

8. Finally, wait until everything is settled 

![Wait](https://i.imgur.com/EhL2eYm.png)

### If you get this :

![Success Install](https://i.imgur.com/eXkvz1J.png)

### All Done 🥳 ! Termsteel and installed on your machine and you can now fully enjoy it 
* To see the various possible functions of Termsteel go to [**Termsteel Usage**](github)

### On the other hand, if you get this : 

![Install Failed](https://i.imgur.com/bmAguJV.png)

### It's frustrating 😥 but if you get this error it means that something went wrong with the installation. 
* Don't panic I've made a page called [**Troubleshouting Installer Error**](github) which might help you 
