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

Replace highlighted path with your Microsoft access database as shown below

![eclipse-replacement](./images/win-generic/package-explorer-resources.png)


NOTE: Remember to use double back slash to represent a single slash in java language

## 3. How to bind external resources (like images, texts, databases etc.) in jar file of your java project

* Make a package inside your src folder of your project as shown in image 

* To make a folder right click on src folder select new and then select folder

* This action will open a dialog box simply give some name to that folder and click ok button

* Keep all external files inside it (by dragging files from windows explorer to eclipse/net beans IDE and dropping them to newly created folder)

* A popup will open and asks you whether to copy files or link them, choose copy files and press ok

![image](./images/win-generic/package-explorer-resources.png)

### How to Copy resources to and external folder on your drive from jar/executable

```java
InputStream footerStream = this.getClass().getResourceAsStream("/resources/footer.txt");
FileOutputStream fos=null;
byte [] buffer=new byte[1];
int read=0;
try{
fos=new FileOutputStream("your path\\footer.txt");
	PrintWriter pos=new PrintWriter(fos);
	while((read=footerStream.read(buffer))>0){
		fos.write(buffer,0,read);	

}
catch (Exception e) {
e.printStackTrace();
}

```

Replace ```"your path\\footer.txt"``` in above program with your output path

**Possible errors and solutions**

1. The File may Not be written in windows OS because of UAC (User Account Control) Settings

Sol: _Disable UAC or use different path or drive for output file_

NOTE:

1. Do not use relative paths to locate resources in a jar file.
2. Use forward slashes to represent a path in jar file but use your Operating Systems. Conventions to represent destinations (for e.g. Windows uses backward slash to represent paths).
