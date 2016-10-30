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

3) open an new shell, change to directory ./ElbfischV2x/samples/opcuaclient and type

<pre><code>>./launch.sh com.msk.test.ClientTester</code></pre>

The dashboard launcher shows up. Select the "client" dashboard.

!https://github.com/mskgmbh/elbfisch/blob/gh-pages/images/DashboardClient.png!

The client application is running and instantly starts to communicate with the server as can be observed on the dashboards.

How do server and client manage to exchange signals ?

Let's first have a look on the server. In this example it implements one Elbfisch module (./src/com/msk/test/ServerMain.java).
ServerMain owns the following signals:

```java
   toggle      = new Logical(this,"toggle" ,false);
   lastCommand = new SignedInteger(this,"lastCommand");
   analogValue = new Decimal(this,"analogValue");
   comment     = new CharString(this,"comment");
   handshake   = new Handshake(this, "handshake", null);
```
which all can be accessed via OPC UA.
The only thing, you have to do is to enable the OPC UA service inside ./cfg/org.jpac.Configuration.xml.

```xml
...
    <org.jpac.JPac>
...
        <OpcUa>
            <ServiceEnabled comment="enables the opc ua service">true</ServiceEnabled>
            <ServicePort comment="port over which the opc ua service is provided">12685</ServicePort>
            <ServiceName comment="name of the server instance">elbfisch</ServiceName>
            <MinSupportedSampleRate comment="minimum supported sample rate">10.0</MinSupportedSampleRate>
            <DefaultAccessLevel comment="access levels can be NONE,READ_ONLY,READ_WRITE">READ_WRITE</DefaultAccessLevel>
            <BindAddresses>
                <BindAddress comment="bind address">localhost</BindAddress>
                <!--BindAddress comment="bind address">192.168.0.52</BindAddress-->
            </BindAddresses>
        </OpcUa>
...
    </org.jpac.JPac>
...
```
If you follow the example above, your Elbfisch application will offer its service under the URL

<pre><code>opc.tcp://localhost:12685/elbfisch/</code></pre>

Now turn your attention to our small OPC UA client (./src/com/msk/test/ClientMain.java)
It implements the following signals, which all refer to an external server defined by the given URI 
```java
            toggle      = new IoLogical(this, "toggle", new URI("opc.tcp://localhost:12685/elbfisch/2/Main.toggle"), IoDirection.INPUT, 10.0, null, 2, false);
            lastCommand = new IoSignedInteger(this, "lastCommand", new URI("opc.tcp://localhost:12685/elbfisch/2/Main.lastCommand"), IoDirection.INPUT, 10.0, null, 2, false);
            handshake   = new Handshake(this, "handshake", new URI("opc.tcp://localhost:12685/elbfisch/2/Main.handshake"), 10.0, null, 2, false);
            comment     = new IoCharString(this, "comment", new URI("opc.tcp://localhost:12685/elbfisch/2/Main.comment"), IoDirection.INPUT, 10.0, null, 2, false);
            analogValue = new IoDecimal(this, "analogValue", new URI("opc.tcp://localhost:12685/elbfisch/2/Main.analogValue"), IoDirection.INPUT, 10.0, null, 2, false);
```
These signals can internally be used as normal Elbfisch signals. The communication to the external server is transparent to your application code. The only thing you have to do is to place the following lines into the clients ./cfg/org.jpac.Configuration.xml.
The tag opc.tcp tells the vioss (versatile input output subsystem) of the Elbfisch runtime system to use the given driver if it encounters IoSignals with URIs referencing the protocol "opc.tcp".
Other procotols, such as Beckhoffs ADS could be used in parallel.

```xml
<org.jpac.vioss>
        <IOHandler>
            <opc.tcp>org.jpac.vioss.opcua.IOHandler</opc.tcp> 
            ...
        </IOHandler>
</org.jpac.vioss>
```
Look at the source code of both server and client and see, how they communicate to each other. Feel free to modify the code and play with it. 

**That's it !**




