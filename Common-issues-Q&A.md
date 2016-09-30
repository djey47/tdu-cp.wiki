# TDU issues

## TDU does not start on Windows 8/10?!
TDU should work on Windows 8 and 10. But, some tweaking might be necessary.

Here is an interesting thread to follow: http://forum.turboduck.net/threads/33574-tdu-on-windows-10?p=586829

# TDUCP issues
Current issues on GitHub project: https://github.com/djey47/tdu-cp/issues

## Unable to start TDUCP update / Patch HD tool
* Make sure Java 8 is installed and up-to-date
* Some systems can't properly locate java executable when running as administrator. So, try using **-noadmin** launcher instead.

## TDU Modding Tools application does not work anymore with TDUCP
* You have to use latest reference file (**VehicleSlots.xml**) provided in TDUCP archive. Replace file in **TDUMT\xml** directory
* Also, make sure to use latest **Euro\Bnk\Database\cameras.bin** file. Replace file in **TDUMT\xml\default\directory**
* Have you updated TDUMT with latest libraries? 

More information at TDUMT downloads page: http://forum.turboduck.net/threads/3739-djey-tdu-modding-tools-1162

## TDU Performance Editor application does not work anymore with TDUCP
 You have to use latest reference file (**carData.mdb**) provided in TDUCP archive. Replace file in TDUPE directory.
