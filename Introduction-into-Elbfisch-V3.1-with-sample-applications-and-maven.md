* Elbfisch V3.1 and its further components are available via Maven repository now.

**You can learn here:**
* how to download Elbfisch sample programs and get them easily to work using central Maven repository

**HINT:** A brief description of more elbfisch features you can find [here](http://www.elbfisch.org/docs/introduction.pdf)

**HINT:** A brief lecture you can find [here](http://www.elbfisch.org/docs/ElbfischLecture.pdf)

**Prerequisites:**

* java version "1.8.0_101" or later installed on your development machine. Check by

<pre><code>>java -version</code></pre>

* Apache Maven 3.6.3 or later installed on your development machine.
For installation of Maven check [here](https://maven.apache.org/install.html)

* A Development IDE of your choice which has possibility to use Github and Maven Build Management Tool 

**Steps:**

* There is just one third party dependency 'naturalcli' to be installed to your local maven repository as this can't be received fully automatically:
    * Download naturalcli-1.2.3.jar from [Sourceforge repository](https://sourceforge.net/projects/naturalcli/files/Natural%20CLI%20for%20Java/1.2.3/) into a directory of your choice on your machine.
    * Install it to your local maven repository:
<pre><code>mvn install:install-file -Dfile=_**path-to-downloaded-jar-file**_ -DgroupId=naturalcli -DartifactId=naturalcli -Dversion="1.2.3" -Dpackaging=jar</code></pre>


We have uploaded several sample projects to github. So you can download them from there and the rest will be done automatically by Maven.
We will show you the download annd build process as it is done with Eclipse IDE. (There are ore descriptions on how to get a github project with other IDE's on the net, ,too).

Here is a list of examples you can download from Github:
* [A basic signal usage example project](https://github.com/mskgmbh/elbfisch.samples.signalsample)
* [A sample project showing elbfisch usage on a raspberry pi](https://github.com/mskgmbh/elbfisch.samples.raspi)
* [A sample project showing elbfisch usage on a Revolution Pi](https://github.com/mskgmbh/elbfisch.samples.revpi)
* [An OPC-UA server example project](https://github.com/mskgmbh/elbfisch.samples.opcua.server)
* [An OPC-UA client example project](https://github.com/mskgmbh/elbfisch.samples.opcua.client)
* [A server example project using elbfisch's own communication protocol (ef)](https://github.com/mskgmbh/elbfisch.samples.ef.server)
* [A client example project using elbfisch's own communication protocol (ef)](https://github.com/mskgmbh/elbfisch.samples.ef.client) 
* [A modbus client example project](https://github.com/mskgmbh/elbfisch.samples.modbus.client)
* [An ads client example project](https://github.com/mskgmbh/elbfisch.samples.ads.client)

The following steps to download the sample and build it, can be done with each listed sample, just change the github url.

1. Go to Github (using one of the links above) and copy the Git repositories URL into clipboard.

![Copy Github URL](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Copy_UrlFromGit.png)

2. * Open Eclipse IDE and go to **_File -> Import..._**
   * Select **_Projekt from Git_** and click **_Next_**.

![Copy Github URL](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Projects_From_Github.jpg)

3.Select **_Clone URI_** and cxlick **_Next_**

![Copy Github URL](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Select_Repository_Source.jpg)

4. Now insert the copied URI of the Github repository and click **_Next_**. You do not need to enter any authentication data
![Copy repository URI](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Insert_Git_URL2Eclipse.png)
5. Now select the **master** branch and click **_Next_**.

![Select branch](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Select_Branch_Selection.jpg)

6.Then enter the location where the project should be saved locally and click **_Next_**.

![Enter local destination](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Select_Local_destination.jpg)

7.Set option **_Import as general project_** and click**_Next_**.

![Maven loaded dependency](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Select_Project_Import_Wizard.jpg)

8. Name the local Eclipse project and click **_Finish_**

![Name project](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Select_Project_Name.jpg)

9 After finishing the import right-click the project and select **_Configure -> Convert to Maven Project_**

![Convert to maven](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Eclipse_Import_Select_Project_Convert_To_Maven.jpg)

Maven will now load all the necessary dependencies. This may take a little moment.
After that you can build and execute the sample.

***Here you are ! Elbfisch sammple is ready to swim with maven.***

Follow "[diverse tutorials](https://github.com/mskgmbh/elbfisch/wiki)" concerning Java FX, OPC UA, the Elbfisch console, the VIOSS (versatile IO sub system) used to interface Modbus/TCP, Siemens S7 12xx,15xx, Beckhoff ADS, OPC UA counterparts.

[Home](https://github.com/mskgmbh/elbfisch/wiki)

