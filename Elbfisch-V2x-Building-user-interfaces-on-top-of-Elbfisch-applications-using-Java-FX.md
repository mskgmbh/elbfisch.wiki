You can learn here:
* how to install an elbfisch runtime environment on a machine (Windows, Linux, MacOSX)
* how to run an Elbfisch application
* how to use JavaFX controls to build user interfaces on top of your Elbfisch application
* how to use OPC UA to interface with other OPC UA clients and servers

**HINT:** A brief description of more elbfisch features you can find "here":http://www.elbfisch.org/docs/introduction.pdf

**HINT:** A brief lecture you can find "here":http://www.elbfisch.org/docs/ElbfischLecture.pdf

Prerequisites:

* java version "1.8.0_101" or later installed on the target machine. Check by

<pre><code>>java -version</code></pre>


1) Change to a working directory of your choice

2) Download the tarball "ElbfischV2x.tar":https://github.com/mskgmbh/elbfisch/blob/gh-pages/downloads/ElbfischV2x.tar and place it inside your working directory

3) extract the tarball 

<pre><code>>tar -xzf ./ElbfischV2x.tar</code></pre>

 A directory named ElbfischV2x should show up with the following contents:

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/ElbfischV2x.png!

*JavaFX samples:*

change to directory ./ElbfischV2x/samples/fx and have a look at readme.txt. You will find several command lines you can easliy check out by typing (for example)

<pre><code>>./launch.sh org.jpac.fx.test.ToggleButtonTester</code></pre>

All source code can be found in ./src

*Using Dashboards*

Dashboards assist you, to test and observe your Elbfisch application.

Try out 

<pre><code>>./launch.sh org.jpac.fx.test.DashboardLauncherTester</code></pre>

The following dialog shows up:

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardLauncher.png!

It display a list of dashboards. In our case actually only one dashboard named "all" is available. Select it and press "launch selected".

Now the dashboard named "all" is displayed which shows a list of all signals available in our small Elbfisch application. 

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/Dashboard.png!

Press "connect" to attach it to the signals of the Elbfisch application which currently runs in the background. It consist of one Elbfisch module called "Main" 
which owns all of the signals shown by the dashboard (Have a look at org/jpac/fx/test/SignalTableTestModule.java for its implementation).

<pre><code>```javascript
    this.toggleSignal        = new Logical(this,"toggleSignal");
    this.decimalSignal       = new Decimal(this,"decimalSignal");
    this.signedIntegerSignal = new SignedInteger(this,"signedIntegerSignal");
    this.charStringSignal    = new CharString(this,"charStringSignal");
    this.cycleCounter        = new SignedInteger(this,"cycleCounter");
```</code></pre>

Our module "Main" does not do very useful things. It simply increments its signal Main.cycleCounter which is reflected on the dashboard:

<pre><code>
```java
    @Override
    protected void work() throws ProcessException {
        int       i         = 0;
        try{
            Log.info("started");
            do{
                cycleCounter.set(i++);
                oneSecond.await();     //line 70
                cycleCounter.set(i++);
                oneSecond.await();     //line 72  
            }
            while(true);
        }
        finally{
            Log.info("stopped");
        }
    }
```
</code></pre>

Now have a look on the :StackTrace signals. They help us finding out, on which program line the module currently await()s the next process event, 
which in this example is simply the expiration of a period of time (1 sec). See the line number change between 70 and 72 on the dashboard.

All signal marked with an exclamation marked are currently invalid. In this example never set to a value.

Try out toggling Main.toggleSignal by pressing the button in the edit column

Do the same for Main.decimalSignal, Main.signedIntegerSignal, Main.charStringSignal

If the entered values are invalid they are displayed red.
If the values shown in the edit column do not reflect the actual values inside module, they are displayed blue.

Play with it.

*OPC UA samples:*

change to directory ./ElbfischV2x/samples/opcuaclient and type

<pre><code>>./launch.sh com.msk.test.ClientTester</code></pre>

All source code can be found in ./src
