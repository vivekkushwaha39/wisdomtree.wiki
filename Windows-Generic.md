# Windows Generic tips

## 1. How to install .net 3.0/3.5 with windows installation disc

Copy This Folder From Windows Installation Disc (Located under sources folder of installer disc) Into Your Local Drive (i.e. c:)
![image](https://user-images.githubusercontent.com/21969698/183297602-b968cefb-ead8-4628-855d-053ae8d45a5e.png)

And use this command line (open Command Window as administrator)  :->

```cmd
dism.exe /Online /Enable-Feature /FeatureName:Netfx3 /all /source:c:\sxs
```

## 2. How To use Database In java without configuring  odbc  database 

con = DriverManager.getConnection("jdbc:odbc:Driver={Microsoft Access Driver (\*.mdb, \*.accdb)};" +"<span style="background-color:yellow">DBQ=D:\\Work\\from old hard disk\\dist\\setups\\db\\phone.mdb</span>");

![Driver syntax](images/win-generic/driverconn.png)