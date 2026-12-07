# ICCID-IMSI-Cell-Phone
Methods to get the ICCID, IMSI, Phone number and other identifiers hidden in the latest Android release, by the 31 APIs to the present.

We can check that ADB is running with
```
adb version
```
that returns which version of ADB tool is installed on local PC.

If we get an error, or nothing appears, you need to stop and restart ADB tool with:
```
adb kill-server
adb start-server
```
after have installed the right ADB tool for your smartphone, whereas some brands require their proprietary suite to run debug commands via ADB (es.: Samsung has its own suite to download by their official website, but also Huawei and others).

Next, run the command to view your current ICCID associated with the SIM card you've just inserted into your smartphone—or, if applicable, with one of the two SIM cards:
```
adb shell service call iphonesubinfo 13
```

If you want to view all the ICCIDs corresponding to the SIM cards inserted in the phone throughout the entire history that is stored, use the following Powershell command:
```
adb shell service call isub 1
```

![Logo](https://imgur.com/FKtGsEn)

You can also try retrieving a list of network information from your Android device, where you'll see the IMSI numbers for the respective mobile numbers, though they'll be partially obscured by asterisks:
```
adb shell dumpsys isub
```
you'll get this kind of output

![Logo2](https://imgur.com/ehJCGrU)

If you want to read the IMSI numbers in plain text, you'll need to insert the SIM card into a smart card reader, a topic I'll cover in the next repository.
