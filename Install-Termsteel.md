<p align="center"><img src="https://raw.githubusercontent.com/afi-dev/Termsteel/main/.github/assets/termsteel_banner.png"></p>

# Install Termsteel

## Pre-installation Note
- Termsteel requires a minimum of **`1GB`** of RAM to function properly.

- You will need python `3.0` or `higher`

## List of available installations

* [**Linux**](#user-content-linux)
* [**Windows**](#user-content-windows-wsl2)
* [**MacOSX**](#user-content-macosx)

---

### Linux

| **1. Requirements**

- Make sure you have installed `curl`

| **2. List of instructions for installing termsteel**

**1.** Run Termsteel Installer using :

```
curl -sSL https://raw.githubusercontent.com/afi-dev/Termsteel/main/installer.sh | sudo bash
```

**You should have :**

<p align="center"><img src="https://i.imgur.com/5glZuLQ.png"></p>

**2.** Click on `Install Termsteel` 

**If you get popups that ask you to install certain things needed for installation, just `accept` and it will install the necessary dependencies for the installation of termsteel**

<p align="center"><img src="https://i.imgur.com/QfLoqGm.png"></p>
<p align="center"><img src="https://i.imgur.com/zhj5vG7.png"></p>

**3.** Select `latest version` of Termsteel or the `version you like`

<p align="center"><img src="https://i.imgur.com/FnP42yX.png"></p>

**4.** Accept `MIT License` and `EULA Agreements`

<p align="center"><img src="https://i.imgur.com/1Lb129r.png"></p>
<p align="center"><img src="https://i.imgur.com/WckSF7i.png"></p>

**5.** Finally, wait until everything is settled 


<p align="center"><img src="https://i.imgur.com/434jkOM.png"></p>

**If you get this :**

<p align="center"><img src="https://i.imgur.com/JT3LNnu.png"></p>

```
All Done 🥳 ! Termsteel and installed on your machine and you can now fully enjoy it
```

* To see the various possible functions of Termsteel go to [**Termsteel Usage**](github)

**On the other hand, if you get this :**

<p align="center"><img src="https://i.imgur.com/6uPt6t7.png"></p>

```
It's frustrating 😥 but if you get this error it means that something went wrong with the installation.
``` 

* Don't panic I've made a page called [**Troubleshouting Installer Error**](https://github.com/afi-dev/Termsteel/wiki/Troubleshooting) which might help you 

----

### Windows (WSL2)

**⚠️ Important Note** : Termsteel does not work natively on windows but can still be installed on Windows using WSL

| **1. Requirements**

- Make sure you have a machine that supports `virtualisation`

- Make sure you have WSL `enabled` on your Windows.

- Make sure you have `Windows 10` versions `2004` and `later` (build 19041 and later) or `Windows 11`

| **2. List of instructions for installing termsteel**

**1.** Install a `subsystem` of your choice like `debian` or `ubuntu` to install Termsteel in the `Microsoft Store` and install it on your Windows

<p align="center"><img src="https://i.imgur.com/sGe2PTk.png"></p>

And run it : 

![Run debian sub-system](https://i.imgur.com/20mQ5yJ.png)

**2.** Choose a `username` and a `password` and `update & upgrade your subsystem` using

```
sudo apt-get update && sudo apt-get upgrade && sudo apt-get full-upgrade
```

<p align="center"><img src="https://i.imgur.com/MAa1zsd.png"></p>

**3.** Install curl using

```
apt-get install curl
```

**4.** Run Termsteel installer using 
```
curl -sSL https://raw.githubusercontent.com/afi-dev/Termsteel/main/installer.sh | sudo bash
```

**You should have :**

<p align="center"><img src="https://i.imgur.com/wFM36cX.png"></p>

**5.** Click on `Install Termsteel` 

**If you get popups that ask you to install certain things needed for installation, just `accept` and it will install the necessary dependencies for the installation of termsteel**

<p align="center"><img src="https://i.imgur.com/agKkkkW.png"></p>
<p align="center"><img src="https://i.imgur.com/XAJpsDj.png"></p>

**6.** Select `latest version` of Termsteel or the `version you like`

<p align="center"><img src="https://i.imgur.com/ZKQOdsO.png"></p>

**7.** Accept `MIT License` and `EULA Agreements`

<p align="center"><img src="https://i.imgur.com/YuG7wG9.png"></p>
<p align="center"><img src="https://i.imgur.com/kfVV32a.png"></p>

**8.** Finally, wait until everything is settled 


<p align="center"><img src="https://i.imgur.com/EhL2eYm.png"></p>

**If you get this :**

<p align="center"><img src="https://i.imgur.com/eXkvz1J.png"></p>

```
All Done 🥳 ! Termsteel and installed on your machine and you can now fully enjoy it
```

* To see the various possible functions of Termsteel go to [**Termsteel Usage**](github)

**On the other hand, if you get this :**

<p align="center"><img src="https://i.imgur.com/bmAguJV.png"></p>

```
It's frustrating 😥 but if you get this error it means that something went wrong with the installation.
``` 

* Don't panic I've made a page called [**Troubleshouting Installer Error**](https://github.com/afi-dev/Termsteel/wiki/Troubleshooting) which might help you 

----

### MacOSX

| **1. Requirements**

- Make sure you have installed `brew`

| **2. List of instructions for installing termsteel**

**1.** Run Termsteel Installer using :

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/afi-dev/Termsteel/main/mac_installer.sh)"
```

**You should have :**

<p align="center"><img src="https://i.imgur.com/DEpo5x3.png"></p>

**2.** Click on `Install Termsteel` 

**3.** Accept `MIT License` and `EULA Agreements`

<p align="center"><img src="https://i.imgur.com/gMODATV.png"></p>
<p align="center"><img src="https://i.imgur.com/DXKW22s.png"></p>

**4.** You will get a popup that tells you to pay attention to your terminal when it requires administrator permission, just press `Ok` and the installation will begin

<p align="center"><img src="https://i.imgur.com/cgjgz9J.png"></p>

**5.** Finally, wait while standing in front of your terminal until everything is settled 

In my case I did need to give the administrator permission by entering my password, this won't necessarily happen to you but just pay attention to it so you don't wait forever ^^, after that the installation will continue normally.

<p align="center"><img src="https://i.imgur.com/TfTAsD1.png"></p>
<p align="center"><img src="https://i.imgur.com/gc4NWbO.png"></p>

**If you get this :**

<p align="center"><img src="https://i.imgur.com/VMnu01t.png"></p>

```
All Done 🥳 ! Termsteel and installed on your machine and you can now fully enjoy it
```

* To see the various possible functions of Termsteel go to [**Termsteel Usage**](github)

**On the other hand, if you get this :**

<p align="center"><img src="https://i.imgur.com/0wuMm1x.png"></p>

```
It's frustrating 😥 but if you get this error it means that something went wrong with the installation.
``` 

* Don't panic I've made a page called [**Troubleshouting Installer Error**](https://github.com/afi-dev/Termsteel/wiki/Troubleshooting) which might help you 

----


