**You can learn here:**
* how to access signals of an Elbfisch application using OPC UA

**HINT:** A brief description of more elbfisch features you can find "here":http://www.elbfisch.org/docs/introduction.pdf

**HINT:** A brief lecture you can find "here":http://www.elbfisch.org/docs/ElbfischLecture.pdf

**Using dashboards:**

1) If not already done, "install Elbfisch V2x":https://github.com/mskgmbh/elbfisch/wiki/Elbfisch-V2x-Installation-guide

2) change to directory ./ElbfischV2x/samples/opcuaserver and type

<pre><code>>./launch.sh com.msk.test.ServerTester</code></pre>

The dashboard launcher shows up. Select the "server" dashboard.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardServer.png!

The server application is running.

3) open an new terminal session, change to directory ./ElbfischV2x/samples/opcuaserver and type

<pre><code>>./launch.sh com.msk.test.ClientTester</code></pre>

The dashboard launcher shows up. Select the "client" dashboard.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardClient.png!

The client application is running and instantly starts to communicate with the server as can be observed on the dashboards.








It displays a list of dashboards. In our case actually only one dashboard named "all" is available. Select it and press "launch selected".

Now the dashboard named "all" is displayed which shows a list of all signals available in our small Elbfisch application. 
Press "connect" to attach it to the signals of the Elbfisch application which currently runs in the background.
 
!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardAll.png!

It consist of one Elbfisch module called "Main" which owns all of the signals shown by the dashboard (Have a look at org/jpac/fx/test/SignalTableTestModule.java for its implementation).

```java
    this.toggleSignal        = new Logical(this,"toggleSignal");
    this.decimalSignal       = new Decimal(this,"decimalSignal");
    this.signedIntegerSignal = new SignedInteger(this,"signedIntegerSignal");
    this.charStringSignal    = new CharString(this,"charStringSignal");
    this.cycleCounter        = new SignedInteger(this,"cycleCounter");
```
Our module "Main" does not do very useful things. It simply increments its signal Main.cycleCounter:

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
Now have a look on the :StackTrace signals. They help us finding out, on which program line the module currently await()'s the next process event. In this example this is simply the expiration of a period of time (1 sec). See the line number change between 70 and 72 on the dashboard.

All signals marked with an exclamation mark are currently invalid. In this example they were never set to a value.

Try out toggling Main.toggleSignal by pressing the button in the edit column.

Edit Main.decimalSignal, Main.signedIntegerSignal, Main.charStringSignal, too to see what happens.

If the entered values are syntactically invalid or out of range they are displayed red.
If the values shown in the edit column do not reflect the actual values inside the module, they are displayed blue.

Use the context menue to invalidate signals.

Play with it.

All source code can be found in ./src

*Creating new dasboards*

On the dasboard launcher click "create new".

The dashboard editor shows up

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardEditor.png!

Enter an '*' (which actually serves as a wild card character) into the entry field at the top of the dialog and press enter.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DasboardEditorAll.png!

The table beneath is filled up with all signals available in this small sample application.

Deselect certain signals or modify the search string for example by entering a partial qualified identifier to just select a subset of the signals to be taken over to the new dashboard.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardEditorUserSignalsOnly.png!

Enter the name of the new dashboard (i.e. 'UserDefinedSignals') into the entry field at the bottom of the dialog and press 'create dashboard' to create it.

The new dashboard is displayed.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardUserSignalsOnly.png!

Its name appears in the list of launchable dashboards inside the dashboard launcher. 

On closing the dashboard launcher the last state of all dashboards is stored to disk.

```
./cfg/dashboards/*.dbd
```
All created dashboards can be displayed simultaneously and freely arranged on the screen.

**That's it !**




