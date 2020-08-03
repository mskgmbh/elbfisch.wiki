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
<pre><code>mvn install:install-file -Dfile=<path-to-downloaded-jar-file> -DgroupId=naturalcli -DartifactId=naturalcli -Dversion=1.2.3 -Dpackaging=jar</code></pre>


We have uploaded several sample projects to github. So you can download them from there and the rest will be done automatically by Maven.
We will show you the download annd build process as it is done with Eclipse IDE. (There are ore descriptions on how to get a github project with other IDE's on the net, ,too).

Here is a list of examples  you can download from Github:
* 
* 
* 
* 
...

The following steps to download the sample and build it, can be done with each listed sample, just change the github url.

1. Go to Github (using one of the links above) and copy the Git repositories URL into clipboard.
![Copy Github URL](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/add git repo 1.png)
2. In Eclipse IDE go to **Window -> Show view -> Other... -> Git-Repositories** and the select **Clone a GIT Repository**
![Copy Github URL](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/clone git repo 1.png)
3. Create a new maven project in a Development-IDE of your choice.
![Copy Github URL](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Copy_UrlFromGithub.png)
4. Add these dependencies to your project's POM file:

![Elbfisch's POM dependency](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Elbfisch_POM_Dependencies.jpg)
 
5. After saving the POM file you will see that maven has loaded and installed all necessary dependencies from the central maven repository to your local machine:

![Maven loaded dependency](https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Maven_loaded_dependencies.jpg)

***Here you are ! Elbfisch is ready to swim with maven.***

Follow "[diverse tutorials](https://github.com/mskgmbh/elbfisch/wiki)" concerning Java FX, OPC UA, the Elbfisch console, the VIOSS (versatile IO sub system) used to interface Modbus/TCP, Siemens S7 12xx,15xx, Beckhoff ADS, OPC UA counterparts.

[Home](https://github.com/mskgmbh/elbfisch/wiki)

