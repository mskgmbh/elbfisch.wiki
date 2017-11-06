You can learn here:
* how to install an elbfisch runtime environment on a raspberry pi
* how the gpio of the raspberry can be accessed using elbfisch vioss (versatile input/output subsystem)
* how elbfisch modules can synchronize on process events.

**HINT:** A brief description of more elbfisch features you can find "here":http://www.elbfisch.org/docs/introduction.pdf

**HINT:** A brief lecture you can find "here":http://www.elbfisch.org/docs/ElbfischLecture.pdf

**Prerequisites:**
- RevPi Core 
- RevPi DIO (if present)
- RevPi AIO (if present)

1) Prepare your RevPi:
*  Configure the AIO using the PiCtory application as shown in Fig.1.1 (DIO can be used using factory settings
!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/AppDir.png!
Fig.1.1 configuration of the InputValue_1 and OutputValue_1 of the AIO

2) change directory to /usr/local

<pre><code>root@raspberrypi:/#cd /usr/local</code></pre>

3) Download the tarball "ElbfischV2.2RevPiSample.tar":https://github.com/mskgmbh/elbfisch/blob/gh-pages/downloads/RaspberryPiSample.tar

4) extract the tarball 

<pre><code>root@raspberrypi:/usr/local# tar -xzf ./RaspberryPiSample.tar</code></pre>

 A directory named /usr/local/application should show up now with the following contents:

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/AppDir.png!

5) shortcircuit O_1 and I_1 of the DIO and OutputValue_1 and InputValue_1 of the AIO.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/RaspPi.jpg!

6) cd to the application directory 

<pre><code>root@raspberrypi:cd /usr/local/application</code></pre> 

7) start the the shell script 

<pre><code>root@raspberrypi:/usr/local/application# ./startApplication.sh</code></pre> 

and look what you get on your console:

<pre><code>
111:49:32,992 [INFO:JPac] STARTING
11:49:33,002 [INFO:JPac] awaiting start up signal ...
11:49:34,189 [INFO:main] startCycling requested
11:49:34,191 [INFO:main] startCycling() acknowledged
11:49:34,203 [INFO:JPac] console service started
11:49:34,209 [INFO:JPac] starting up org.jpac.vioss.revpi.IOHandler(revpi://localhost)
11:49:34,210 [INFO:JPac] running in LazyBound mode ...
11:49:34,217 [INFO:Main.SineWaveModule] started
11:49:34,219 [INFO:Main.TriggerModule] started
11:49:34,220 [INFO:Main.LedTestModule] started
>>> Info: failed to open display. Start application from graphical desktop to show Elbfisch dashboards
>>> Info: Elbfisch application started headless ...
</code></pre>

If you get something like shown above: Congratulation, your RevPi application works.
If you have a scope available you can measure a sine wave (+/- 10V) on "OutputValue_1" (AIO) and a toggling digital output signal at "O_1" of the DIO.

The last two lines of the log output starting with ">>>" can be ignored at this point. They will not appear, if the application is started via the graphical desktop (Pixel)

You can stop the application by pressing CTRL-C:

<pre><code>
11:50:45,999 [INFO:ShutdownHook] shutdown requested. Informing jPac ...
11:50:46,009 [INFO:Main] finished
11:50:46,011 [INFO:Main.LedTestModule] finished
11:50:46,057 [INFO:Main.TriggerModule] finished
11:50:46,059 [INFO:Main.SineWaveModule] finished
11:50:46,067 [INFO:JPac] stopping console service ...
11:50:50,399 [INFO:JPac] console service stopped
11:50:50,401 [INFO:JPac] shutting down org.jpac.vioss.revpi.IOHandler(revpi://localhost) ...
11:50:50,405 [INFO:JPac] cycle mode                : LazyBound
11:50:50,406 [INFO:JPac] cycle time                : 10000000 ns
11:50:50,407 [INFO:JPac] min remaining cycle time  : 0 ns (0%)
11:50:50,407 [INFO:JPac] max remaining cycle time  : 9759847 ns (97%)
11:50:50,408 [INFO:JPac] number of cycles exceeded : 4 of 7119 (0%)
11:50:50,409 [INFO:JPac] SHUTDOWN COMPLETE
</code></pre>

8) Alternatively you can start the application via Pixel.
- Login as root
- Open a terminal. 
- Inside the terminal change to /usr/local/application as shown above
- start the application by use of ./startApplication.sh as shown above

After a few seconds the Elbfisch dashboard launcher appears.
- Select dashboard "all"
- Press "launch selected"
- The dashboard showing all relevant signals of this first application appears

**Let's take a closer look at our s(a)imple elbfisch application.**

It consists of 4 Java classes:

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/SamDir.png!

* **Sample** is the formal main program which is used to instantiate the elbfisch modules
* **MainModule** is the main module of this elbfisch application. It instantiates the following modules.
* **TogglePinModule** simply toggles gpio pin#4 of our raspberry pi once a second
* **ReadbackPinModule** simply waits for gpio pin#5 to toggle and generates an apropriate log message

All elbfisch modules run on separate threads.

Let's begin with the elbfisch module **TogglePinModule**.

<pre><code>
```java
/**
 * PROJECT   : Elbfisch - java process automation controller (jPac)
 * MODULE    : TogglePinModule.java
 * VERSION   : -
 * DATE      : -
 * PURPOSE   : 
 * AUTHOR    : Bernd Schuster, MSK Gesellschaft fuer Automatisierung mbH, Schenefeld
 * REMARKS   : -
 * CHANGES   : CH#n <Kuerzel> <datum> <Beschreibung>
 *
 * This file is part of the jPac process automation controller.
 * jPac is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * jPac is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with the jPac If not, see <http://www.gnu.org/licenses/>.
 */

package raspberry;

import java.net.URI;
import java.net.URISyntaxException;
import org.jpac.AbstractModule;
import org.jpac.InconsistencyException;
import org.jpac.InputInterlockException;
import org.jpac.Module;
import org.jpac.OutputInterlockException;
import org.jpac.PeriodOfTime;
import org.jpac.ProcessException;
import org.jpac.SignalAlreadyExistsException;
import org.jpac.WrongUseException;
import org.jpac.vioss.raspi.gpio.LogicalOutput;

/**
 *
 * @author berndschuster
 */
public class TogglePinModule extends Module{
    
    private LogicalOutput pin4;
    
    public TogglePinModule(AbstractModule containingModule, String identifier) throws SignalAlreadyExistsException, InconsistencyException, WrongUseException, URISyntaxException{
        super(containingModule, identifier);
        pin4 = new LogicalOutput(this, "RaspiOutputPin04", new URI("raspigpio:/4"));
    }
    
    @Override
    protected void work() throws ProcessException {
        PeriodOfTime toggleTime         = new PeriodOfTime(1 * sec);//instantiate a period of time event (1 s)
        PeriodOfTime extendedToggleTime = new PeriodOfTime(3 * sec);//instantiate a period of time event (1 s)
        int          cycleCounter       = 0;
        Log.info("started ...");
        pin4.set(false);
        do{
            if (++cycleCounter % 10 != 0){
                toggleTime.await();//wait for 1 second
            }
            else{
                Log.info("delaying toggle ...");
                extendedToggleTime.await();
            }
            pin4.set(!pin4.is(true));
            //Log.info("toggled " + pin4);
        }
        while(true);    
    }

    @Override
    protected void preCheckInterlocks() throws InputInterlockException {
    }

    @Override
    protected void postCheckInterlocks() throws OutputInterlockException {
    }

    @Override
    protected void inEveryCycleDo() throws ProcessException {
        throw new UnsupportedOperationException("Not supported yet."); //To change body of generated methods, choose Tools | Templates.
    }
}
```
</code></pre>

In it's constructor it instantiates an LogicalOutput instance named **pin4**:
It is addressed by the uri "raspigpio:/4" which is used by elbfisch vioss (versatile input/output subsystem) to locate it.

<pre><code>pin4 = new LogicalOutput(this, "RaspiOutputPin04", new URI("raspigpio:/4"));</code></pre>

The main activity is done inside the work() method. It first instantiates the process event PeriodOfTime which can be used by an elbfisch module to delay a certain activity for given amount of time (here 1 second). Then it runs into a loop in which it simply toggles the pin every second.

<pre><code>pin4.set(!pin4.is(true));</code></pre>

(Every ten'th second the toggle is delayed for another 2 seconds (extendedToggleTime).)

The elbfisch module **ReadBackPinModule** simply waits for gpio pin#5 to toggle and log's this event.

<pre><code>
```java
/**
 * PROJECT   : Elbfisch - java process automation controller (jPac)
 * MODULE    : ReadBackPinModule.java
 * VERSION   : -
 * DATE      : -
 * PURPOSE   : 
 * AUTHOR    : Bernd Schuster, MSK Gesellschaft fuer Automatisierung mbH, Schenefeld
 * REMARKS   : -
 * CHANGES   : CH#n <Kuerzel> <datum> <Beschreibung>
 *
 * This file is part of the jPac process automation controller.
 * jPac is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * jPac is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with the jPac If not, see <http://www.gnu.org/licenses/>.
 */

package raspberry;

import java.net.URI;
import java.net.URISyntaxException;
import org.jpac.AbstractModule;
import org.jpac.EventTimedoutException;
import org.jpac.InconsistencyException;
import org.jpac.InputInterlockException;
import org.jpac.Module;
import org.jpac.NextCycle;
import org.jpac.OutputInterlockException;
import org.jpac.PeriodOfTime;
import org.jpac.ProcessException;
import org.jpac.ShutdownRequestException;
import org.jpac.SignalAlreadyExistsException;
import org.jpac.WrongUseException;
import org.jpac.vioss.raspi.gpio.LogicalInput;
import org.jpac.vioss.raspi.gpio.LogicalOutput;

/**
 *
 * @author berndschuster
 */
public class ReadBackPinModule extends Module{
    
    private LogicalInput  pin5;
    
    public ReadBackPinModule(AbstractModule containingModule, String identifier) throws WrongUseException, URISyntaxException, SignalAlreadyExistsException, InconsistencyException{
        super(containingModule, identifier);
        pin5 = new LogicalInput(this, "RaspiInputPin05", new URI("raspigpio:/5"));
    }
    
    @Override
    protected void work() throws ProcessException {
        Log.info("started ...");
        try{
        pin5.becomesValid().await();//wait, until the signal pin5 becomes valid
        do{
            try{
            Log.info("pin #5: "  + pin5);
            pin5.toggles().await(2 * sec);//wait, until pin5 changes it's state
            }
            catch(EventTimedoutException exc){
                Log.info("!!!!!!!!!!!!!! toggle time exceeded !!!!!!!!!!!!!!!!!!!!!");
            }
        }
        while(true);    
        }
        catch(ShutdownRequestException exc){
                Log.error("shutting down ... ");            
        }
    }

    @Override
    protected void preCheckInterlocks() throws InputInterlockException {
    }

    @Override
    protected void postCheckInterlocks() throws OutputInterlockException {
    }

    @Override
    protected void inEveryCycleDo() throws ProcessException {
        throw new UnsupportedOperationException("Not supported yet."); //To change body of generated methods, choose Tools | Templates.
    }

}
```
</code></pre>

In it's constructor it instantiates the LogicalInput instance named **pin5**:
It is addressed by the uri "raspigpio:/5".

<pre><code>pin5 = new LogicalInput(this, "RaspiInputPin05", new URI("raspigpio:/5"));</code></pre>

The main activity is again done inside the work() method. It first wait's, until the vioss has
read in the pin the first time

<pre><code>pin5.becomesValid().await();</code></pre>

and afterwards, in a loop, it wait's for pin#5 to toggle

<pre><code>pin5.toggles().await(2 * sec);</code></pre>

If the toggle does not occur within 2 second's a EventTimedoutException is thrown.

As pin#4 and pin#5 are shortcircuited, every time the TogglePinModule changes the state of pin#4 the ReadBackPinModule is invoked by the above mentioned **toggles** event. 

Try out, what happens, if you break the shortcircuit

The **MainModule** in this application is trivial. It instantiates the two modules mentioned above and, in its work() method, it simply waits for an event, which can not ocurr (ImpossibleEvent()) 
Have a brief look at it:

<pre><code>
```java
/**
 * PROJECT   : Elbfisch - java process automation controller (jPac)
 * MODULE    : MainModule.java
 * VERSION   : -
 * DATE      : -
 * PURPOSE   : 
 * AUTHOR    : Bernd Schuster, MSK Gesellschaft fuer Automatisierung mbH, Schenefeld
 * REMARKS   : -
 * CHANGES   : CH#n <Kuerzel> <datum> <Beschreibung>
 *
 * This file is part of the jPac process automation controller.
 * jPac is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * jPac is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with the jPac If not, see <http://www.gnu.org/licenses/>.
 */

package raspberry;

import java.net.URI;
import java.net.URISyntaxException;
import org.jpac.ImpossibleEvent;
import org.jpac.InconsistencyException;
import org.jpac.InputInterlockException;
import org.jpac.Module;
import org.jpac.OutputInterlockException;
import org.jpac.ProcessException;
import org.jpac.SignalAlreadyExistsException;
import org.jpac.WrongUseException;
import org.jpac.vioss.modbus.LogicalInput;
import org.jpac.vioss.modbus.LogicalOutput;

/**
 *
 * @author berndschuster
 */
public class MainModule extends Module{

    public MainModule() throws SignalAlreadyExistsException, InconsistencyException, WrongUseException, URISyntaxException{
        super(null,"MainModule");
    }
    
    @Override
    protected void work() throws ProcessException {
        new ImpossibleEvent().await();
    }

    @Override
    public void start(){
        try{
            //invoke my containing modules
            new TogglePinModule(this,"TogglePinModule").start();
            new ReadBackPinModule(this,"ReadbackPinModule").start();
            //then start myself
            super.start();
        }
        catch(Exception exc){
            Log.error("Error: ", exc);
        }
        
    }
    @Override
    protected void preCheckInterlocks() throws InputInterlockException {
    }

    @Override
    protected void postCheckInterlocks() throws OutputInterlockException {
    }

    @Override
    protected void inEveryCycleDo() throws ProcessException {
        throw new UnsupportedOperationException("Not supported yet."); //To change body of generated methods, choose Tools | Templates.
    }
}
```
</code></pre>

The **Sample** class serves as the main program by simply instantiating the MainModule and starting it:


<pre><code>
```java
/**
 * PROJECT   : Elbfisch - java process automation controller (jPac)
 * MODULE    : Sample.java
 * VERSION   : -
 * DATE      : -
 * PURPOSE   : 
 * AUTHOR    : Bernd Schuster, MSK Gesellschaft fuer Automatisierung mbH, Schenefeld
 * REMARKS   : -
 * CHANGES   : CH#n <Kuerzel> <datum> <Beschreibung>
 *
 * This file is part of the jPac process automation controller.
 * jPac is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * jPac is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with the jPac If not, see <http://www.gnu.org/licenses/>.
 */

package raspberry;

import org.jpac.Module;

/**
 *
 * @author berndschuster
 */
public class Sample {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args){
       boolean handles = false;
       try{
            Module mod      = new MainModule();
            mod.start();
            Thread.sleep(2000);
            while(mod.isAlive()){Thread.sleep(100);};     
       }
       catch(Exception exc){
           exc.printStackTrace();
       }
    }
}
```
</code></pre>
