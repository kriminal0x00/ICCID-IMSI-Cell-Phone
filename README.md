# Methods to get ICCID and IMSI via ADB and USB Debug on Android 11+

Following the release of **Android 13**, developers have implemented security measures that **prevent** also the device owner from reading **ICCID** and **IMSI** numbers, reserving that privilege for **mobile carrier** apps and those **pre-installed** by the **manufacturer** system applications, particularly on **Samsung** and **Apple** devices.

We could try to retrieve the ICCID, IMEI and partial IMSI number via **ADB** tool, a suite that includes various commands that can be sent from the `shell` to the Android system, even if the process to obtain **root** privileges on the device has not been executed, through the **Developer Settings** and by enabling USB or wireless debugging.

## Preliminary steps

We can __check__ that __ADB is running__ with
```
adb version
```
that returns which __`version`__ of __ADB tool__ is installed on local PC.
This is a typical output you could have:

```PS C:\WINDOWS\System32> adb version
Android Debug Bridge version 1.0.41
Version 37.0.1-15733141
Installed as C:\platform-tools\adb.exe
Running on Windows 10.0.26300
```

If we get an __error__, or nothing appears, you need to __stop and restart__ ADB tool with:
```
adb kill-server
adb start-server
```
*Note: after have installed the right ADB tool for your smartphone, whereas some brands require their proprietary suite to run debug commands via ADB (es.: Samsung has its own suite to download by their official website, but also Huawei and others).*
<br>
<br>
## Service and Call command on ADB
command allows you to interact with Android system services directly from the command line. It is primarily used for debugging or automating tasks by invoking specific methods of Android services.
To invoke `activity` service, you need to know the method's transaction code and its parameters. 

For example:
<br>
<br> `i32` 32-bit integer
<br> `i64` 64-bit integer
<br> `s16` UTF-16 string
<br> `null` represent a __null__ value
<br> `fd` file descriptor
<br> `str` string


Now, let's see the feature `service` that's followed by an item from all the command you can see with `list` but you need to implement the `call`.

<br>

## ICCID numbers from ADB shell
Next, run the command `iphonesubinfo` to view your current ICCID associated with the SIM card you've just inserted into your smartphone—or, if applicable, with one of the two SIM cards:
```
adb shell service call iphonesubinfo 13
```

ADB returns an output like this:
Result: Parcel(
```
0x00000000: 00000000 00000013 00390038 00390033 '........8.9.3.9.'
0x00000010: 00330035 00300030 00310030 00350030 '5.3.0.0.0.1.0.5.'
0x00000020: 00370034 00380031 00310030 00000038 '4.7.1.8.0.1.8...')
```

*Please note that the `13` may vary depending on the brand, model, Android version, kernel, and other factors specific to your phone.*



<br>

If you want to view __all__ the __ICCIDs__ corresponding to the SIM cards inserted in the phone throughout the entire history that is stored, use the following Powershell command `isub` :

```
adb shell service call isub 1
```

![Logo](https://imgur.com/FKtGsEn.jpg)

*Please note that the `1` may vary depending on the brand, model, Android version, kernel, and other factors specific to your phone.*

<br>

## IMSI from ADB shell (obscured)

Let's see the command: `dumpsys` is a tool that runs on Android devices and provides information about **system services**. Call `dumpsys` from the command line using the ADB to get **diagnostic** output for all system services running on a connected device.

The general syntax for using `dumpsys` is as follows:
```
adb shell dumpsys [-t timeout] [--help | -l | --skip services | service [arguments] | -c | -h]
```
<br>

You can also try retrieving a list of __network__ information from your Android device, where you'll see the __IMSI__ numbers for the respective mobile numbers, though they'll be partially **obscured** by asterisks, with `dumpsys` and `isub` which is the **system service** that allows you to check the status of **phone subscriptions**, for both physical SIM cards and eSIMs, subject to any **restrictions** imposed by the device manufacturer or the carrier.
```
adb shell dumpsys isub
```
you'll get this kind of __output__:

![Logo2](https://imgur.com/ehJCGrU.jpg)

Please note: `subId` isn't the IMSI, that is an **internal index** used by Android OS to list and labeling the **SIM cards** installed into the device. The **IMSI** instead is called __Subscriber ID__, identified as `Subscriber_ID` and the **ICCID** is the **serial number** of the SIM card, expressed with `iccid` or `icc_id`.

<br>

## How to read IMSI in plaintext

If you want to read the IMSI numbers in **plaintext**, you'll need to insert the SIM card into a **smart card reader**, but this it will see in the next repository.
