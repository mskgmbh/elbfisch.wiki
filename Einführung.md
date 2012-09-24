
Opensource- Laufzeitsystem für die komponentenbasierte Implementierung von Automatisierungslösungen mit Java (www.elbfisch.org)
Was ist Elbfisch ?
Die zunehmende Etablierung von Embedded-PC-Systemen im Bereich der Automatisierungstechnik begünstigt den lange überfälligen Schritt, auch industriellen Umfeld objektorientierte Softwareentwicklungsverfahren einzusetzen.
In der Informatik seit langem bekannte Eigenschaften des objektorientierten Paradigmas,
wie Kapselung von Daten und Funktionen,
Wiederverwendbarkeit von Komponenten,
Vererbungshierarchien
ja sogar zwingend erforderliche Grundfunktionen,
wie dynamische Speicherverwaltung und
Schutz vor unkontrolliertem Zugriff auf Speicherbereiche
sind auch heute noch in im eher konservativen Markt der industriellen Automatisierungstechnik angebotenen Entwicklungsumgebungen nicht, oder nur rudimentär vorhanden.
Diese Situation behindert die strukturierte und schnelle Entwicklung von Applikationen.
Elbfisch stellt eine robuste Laufzeitumgebung und einen Kanon einfach anzuwendender Grundfunktionen zur Verfügung, auf deren Grundlage unter Nutzung weit verbreiteter Opensource-Tools, wie
Netbeans/Eclipse – jeweils hochentwickelte integrierte Entwicklungsumgebung für die Entwicklung von Software-Applikationen inkl. grafischer Oberflächen (HMI) und
git,subversion, o.ä. - jeweils robuste um Markt frei erhältliche Versionsmanagementsysteme
die teambasierte Entwicklung objektorientierter Automatisierungapplikationen in Java ermöglicht wird.
Dabei vereinigt Elbfisch altbewährte Verfahren, wie z.B. die zyklische Verarbeitung von Prozesssignalen mit den modernen Konzepten der Objekttechnologie.  
Elbfisch-Applikationen können vollständig auf PC's unter den Betriebssystemen 
Windows XP,7
und Linux 
entwickelt und getestet werden. 
Die Portierung auf das Zielsystem, z.B. ein embedded PC ist dann nur noch ein kleiner Schritt.
Die Laufzeitumgebung, selbst in Java geschrieben, implementiert die Konzepte
Modul
Ereignis 
Signal
Diese werden im Folgenden beschrieben.
Module - Abbildung der Welt, wie sie ist
Das Design von Elbfisch basiert auf dem Grundgedanken, dass eine Automatisierungs-applikation ein Abbild des Prozesses darstellen sollte, den sie zu steuern hat.
Ein Industrieprozess besteht in der Regel aus Aggregaten, die im gegebenen Fall selbst wieder aus Aggregaten bestehen.
Das Modulkonzept von Elbfisch unterstützt die softwaretechnische Abbildung solcher hierarchischer Systeme.
Nehmen wir das Beispiel eines Industrie-Roboters. Dieser besäße einen Drehfuss, 2 Armgelenke, 1 Handgelenk und einen Greifer. Jede dieser Achsen wäre mit einem Antrieb und einer Reihe von Sensorik ausgestattet, die die jeweilige Achse über ihre Position und mögliche Erreichung mechanischer Grenzen informieren.

Abb 1: Elbfisch – Abbildung eines Prozesses mit Modulen
Eine Elbfisch-Applikation wäre konsequent so aufgebaut, dass jedes dieser o.g. Aggregate durch ein entsprechendes Modul repräsentiert wäre. Der Roboter selbst wäre seitens der Applikation als umfassendes Modul implementiert. Die die Aggregate repräsentierenden Module enthielten wiederum Untermodule, die z.B. Lageregler, Endlagenüberwachungen, hier beispielhaft orange und rot eingefärbt.
Jedes dieser Module wäre kontextfrei implementiert. Das heisst es kennt idealerweise nicht das Umfeld, in dem es agiert. Es stellt lediglich seine Funktion an benachbarte oder übergeordnete Module zur Verfügung.
Zum Beispiel könnte der Lageregler einen überlagerten PID-Regler enthalten, der als allgmeingültiges Elbfisch-Modul implementiert ist und aus einer fremden Bibliothek stammt.
Darüberhinaus wird an unserem Beispielroboter schnell deutlich, dass sich einige Module ähneln, oder sogar identisch sind.
Dies wäre zum Beispiel das Modul für den Drehfuss des Roboters. Einmal implementiert ließe es sich durch eine weitere Instanziierung für die Drehachse der Hand wiederverwenden.
Elbfisch stellt für das kontextfreie und geordnete Zusammenspiel der Module ein Laufzeitsystem zur Verfügung. Dieses sorgt dafür, dass alle an einer Applikation beteiligten Module in einem Echtzeit-Zyklus ablaufen.
Abb 2: Elbfisch - Echtzeit-Zyklus
Sie werden von Elbfisch bei Bedarf gestartet, verrichten Ihre Tätigkeit, in dem sie ihre Eingangssignale verarbeiten und anderen Modulen die von ihnen errechneten Ausgangssignale zur Verfügung stellen.
Die Reihenfolge des Ablaufs der Module ist dabei unbekannt und kann durch den Programmierer einer Elbfisch-Applikation nicht beeinflusst werden. 
Signale – Geordneter Datenaustausch zwischen Modulen
Damit der geordnete Datenaustausch zwischen kontextfrei implementierten Modulen rückwirkungsfrei und konsistent ablaufen kann, stellt Elbfisch das Konzept der Signale zur Verfügung.
Signale sind formalisierte Austauschkanäle für Daten zwischen Moduln. Signale werden durch Module angelegt und sind per Definition „Eigentum“ des jeweils anlegenden Moduls. Nur dieses darf schreibend auf das Signal zugreifen. Alle anderen Module können das Signal bei Bedarf lesen.
Synchronisation zum Echtzeit-Zyklus
Die Weiterleitung von Signalen erfolgt zum Echtzeitzyklus synchronisiert. Dies ist ein wichtiger Mechanismus, um die Konsistenz der zwischen den Modulen ausgetauschten Signale sicherzustellen.
Abb 3: Elbfisch – synchroner Austausch von Signalen
Die obige Grafik zeigt ein Modul, das ein blaues und ein violettes Signal erzeugt (producer). Diese Signale werden irgendwann innerhalb des Zyklen n+2 und n+3 durch dieses Moduls verändert (hier durch einen Farbwechsel angedeutet).
Wie man der Grafik entnehmen kann, sind diese Änderungen erst ab Beginn des nächsten Zyklus für die vier verbrauchenden Module sichtbar. Auch die in Magenta angedeutete vorübergehende Änderung des blauen Signals (glitch) schlägt nicht auf die verbrauchenden Module durch. Der zum Ende des Zyklus stabil anstehende Wert wird an die anderen Module weitergeleitet. Diese Weiterleitung (propagation) führt Elbfisch zu Beginn jedes Zyklus aus (siehe hier auch Abb.2). Die Signale sind in der Applikation zu jedem Zeitpunkt konsistent. Dies ist eine wesentliche Voraussetzung dafür, dass kontextfrei implementierte Module in der beschriebenen Weise interagieren können.
Verknüpfung von Signalen über Connections
Signale können über Connections mehrfach verknüpft sein. Ändert sich ein Ursprungssignal, wird diese Änderung im nächsten Zyklus an die gesamte Kaskade lesender Signal weitergegeben.
Abb. 4: Signalkaskade
Daraus folgt für die in Abb. 4 gezeigte Signalkaskade, dass eine Änderung des Ursprungssignals in Modul 1 zu Beginn des nächsten Zyklus auf alle direkt und indirekt angeschlossenen Signale übertragen wird. D.h., dass nicht nur die Module 2,3 und 4 unmittelbar zum nächsten Zyklus über die Änderung informiert werden, sondern auch die Module 5,6 und 7.
Die, wie in der Abb.4 gezeigte Weise verknüpften Signale können nicht - auch nicht durch das besitzende Modul - direkt beschrieben werden. Ausschließlich das Ursprungssignal kann Einfluss auf die der Kaskade angehörenden Signale nehmen.
Signale können gültig und ungültig sein
In Industrieprozessen muss regelmäßig der Umstand berücksichtigt werden, dass ein Signal ungültig wird. Dies kann durch Störung eines Bussystems, einen Drahtbruch, einen Defekt an einem Sensor oder, ein häufiger Fehler, durch fehlende Initialisierung geschehen.
Elbfisch-Signale besitzen deshalb generell die Eigenschaft gültig oder ungültig zu sein. Vor dem ersten Setzen des Signals ist dieses grundsätzlich ungültig, d.h. Es muss zunächst sinnvoll initialisiert werden, bevor es durch nachfolgende Module verwendet werden kann.
Nachdem ein Modul eine interne Fehlerbedingung erkannt hat, kann es alle eigenen Ausgangssignale auf „ungültig“ setzen, damit verbrauchende Module entsprechend auf den Fehlerzustand reagieren können.
Dieser Zustand wird in exakt gleicher Weise an alle direkt oder indirekt verbundenen Signale weitergeleitet wie die Änderung eines Wertes.
Signaltypen – Standards oder Selbstgemacht
Folgende Signaltypen stellt Elbfisch standardmäßig zur Verfügung:
Logical (boolean)
Decimal (double)
SignedInteger (int)
Die Liste möglicher Signaltypen ist unbegrenzt. Weitere, auch strukturierte Signaltypen, wie z.B. Arrays, Records, Strings und Objekte beliebiger Komplexität können ohne Probleme applikationsbezogen implementiert werden.
Ereignisse – die Dynamik eines Prozess abbilden
Ereignisse steuern den Aufruf von Modulen. Module besitzen, die Möglichkeit, explizit auf das Eintreten eines Ereignisses zu warten. Tritt das Ereignis ein, wird das Modul im nächsten Zyklus aktiviert, verrichtet dann die jeweils anstehende Aufgabe und begibt sich anschließend wieder in den Zustand „Wartend auf ein bestimmtes Ereignis“.
Die Anzahl möglicher Ereignisse ist unbegrenzt. Beispiele könnten sein:
Ablauf einer Zeit
Überschreiten/Unterschreiten eines Dezimalwertes
Änderung eines digitalen Eingangs.
Gültig- / Ungültigwerden eines Signals
Beliebige kombinatorische Ereignisse
Das Eintreten einer Fehlerbedingungen
Das Eintreten einer Notausbedingung
Das Beenden der Applikation
Das Nichteintreten eines Ereignisses innerhalb einer Frist
und so weiter …
Über o.g. Ereignisse hinaus steht es dem Anwender frei, auf einfache Weise eigene projektspezifische Ereignisse zu definieren und in seiner Applikation zu verwenden.
Die Überwachung des Prozesses auf Eintreten eines gegebenen Ereignisses nimmt das Elbfisch-Laufzeitsystem dem Programmierer ab.
Ein Modul meldet sich beim Laufzeitsystem als „Wartend auf ein gegebenes Ereignis“ an und nimmt erst dann wieder aktiv am Geschehen teil, wenn das erwartete Ereignis eingetreten ist.
Im Folgenden ist die zentrale work()-Methode eines Elbfisch-Moduls abgebildet.


Diesem einfachen Beispiel kann man leicht entnehmen, wie die ereignisgesteuerte Verarbeitung von Signalen mit Hilfe von Elbfisch funktioniert.
Es handelt sich um ein einfaches, zur Demonstration dienendes Modul, das nichts anderes tut, als ein analoges Signal zu invertieren und dann wieder auszugeben.
Zunächst wartet das Modul darauf, dass alle Eingangssignale gültig sind.
Das Ereignis hierfür lautet „inputSignalsValid“.
inputSignalsValid.await();
Anschließend geht das Module in den Zustand „processing“ über, in dem es in einer Schleife einen analogen Eingangswert einliest und invertiert an eine Ausgangssignal wieder ausgibt 
double value = getAnalogInput().get();
getAnalogOutput().set( -value);
Anschließend wartet es auf die Veränderung des Eingangssignals von mindestens 0.1 einer gegebenen Einheit.

getAnalogInput().changes(value, 0.1).await();

Das Modul wird exakt an dieser Stelle wieder aktiviert, sobald das erwartete Ereignis eintritt.
Diese oben beschriebene Tätigkeit führt dieses Modul unendlich lange innerhalb der inneren Schleife aus, bis z.B. das Eingangssignal ungültig wird. In diesem Fall wird eine SignalInvalidException geworfen. Unser Beispielmodul reagiert in der Weise, dass es sein eigenes Ausgangssignal auf den Zustand „ungültig“ setzt, um verbrauchenden Modulen mitzuteilen, dass die eigene Funktion zur Zeit gestört ist.
 catch(SignalInvalidException ex){
      //input signals have gone invalid
      //invalidate own output signals
      getAnalogOutput().invalidate();
      done = true;
 }
Das Modul fällt daraufhin in den Zustand zurück, in dem es auf das Gültigwerden der eigenen Eingangssignale wartet.
Die Möglichkeit, in Java Ausnahmebedingungen in catch()-Zweigen zu verarbeiten, unterstützt den Programmierer darin, den nominalen Ablauf seiner Steuerungsaufgabe zu programmieren und Ausnahmebedingungen gesondert zu behandeln. Es erspart ihm, sämtliche Ausnahmebedingungen in allen betroffenen Programmstellen auszukodieren.
Dadurch wird Transparenz des Programms erhöht, was wiederum der Qualität zugute kommt.
Unser Beispiel zeigt darüberhinaus auf einfache Weise, wie ein Modul unterschiedliche Zustände einnehmen kann und wie diese, gewissermaßen inline im Code direkt abgebildet werden können. Damit lassen sich auf einfache Weise auch komplexe zustandsabhängige Algorithmen implementieren.
Ein weiteres Beispiel für die effiziente Programmierung von Sonderbedingungen ist hier die Behandlung einer Notaus-Situation.
Sobald eine solche Auftritt, werden alle Module automatisch durch das Elbfisch- Laufzeitsystem über eine EmergencyStopException informiert.
 catch(EmergencyStopException ex){
     Log.error("Error", ex);
     //invalidate own output signals
     analogOutput.invalidate();
     EmergencyStopAcknowledged esa = new EmergencyStopAcknowledged();
     esa.await();             
 }
Unser Beispielmodul bearbeitet diese, indem es zunächst wiederum das eigene Analogausgabesignal auf ungültig setzt und anschließend auf die Aufhebung der Notausbedingung wartet. Wir sehen hier den dritten Zustand dieses Beispielmoduls: „Warten auf die Rücknahme der Notausbedingung“
Abb.5 Zustände und Ereignisse in Elbfisch-Moduln
Anschließend kehrt es wieder in den Zustand zurück, in dem es auf das Gültigwerden der eigenen Eingangssignale wartet – und so weiter …
Elbfisch-Instanzen: Verteilte Automatisierungslösungen mit Elbfisch
Elbfisch stellt einen einfachen Mechanismus zur Kooperation von mehreren Elbfisch-Instanzen über ein konventionelles Netzwerk zur Verfügung. Die Vernetzung der Module erfolgt über sogenannte „remote signals“. Die Signalübertragung erfolgt in Frames, die alle innerhalb eines gegebenen Zyklus geänderten Signale zu einem Zeitpunkt zusammengefasst transportieren.

Abb.6 Verteilte Elbfisch-Instanzen kooperieren über remote signals
Der Signalaustausch erfolgt nach dem Push-Prinzip: Immer dann, wenn sich innerhalb eines Zyklus Signale ändern, werden diese zu einem Frame zusammengefasst und an alle Elbfisch-Instanzen verteilt, die sich für diese Signale interessieren.
Hierarchische Konfiguration
Jede Automatisierungsapplikation benötigt Parameter und Konfigurationsdaten. Diese werden bei Elbfisch in einer zentralen XML-basierten Konfigurationsdatei gehalten.
Jedes Modul kann dort auf einfache Weise seine klassen- oder instanzspezifischen Konfigurationdaten hinterlegen. 
Erinnern wir uns an unseren Roboter, so wird jede Achse, obwohl gegebenenfalls mit identischen Reglern ausgestattet, doch individuell parametriert werden müssen. Mindestens die I/O-Adressen der Prozesssignale werden sich unterscheiden.
Für jede Instanz eines Moduls wird automatisch innerhalb dieser Konfigurationsdatei eine Sektion eingetragen, über die die Instanz individuell parametriert werden kann.
Das Elbfisch-Projekt
Das vorliegende Laufzeitsystem ist stabil und in sich soweit vollständig, dass relevante Automatisierungsapplikationen damit realisiert werden können. 
Erste mit Elbfisch realisierte Projekte beweisen, dass Elbfisch für eine Reihe von Applikationen effizient einsetzbar ist.
Treiber zur Kommunikation mit S7-CPU's über ISO over TCP und mit Modbus-Slaves (z.B. Klemmen von Wago) stehen zur Verfügung.
Dennoch lebt das Elbfisch-Projekt wie jedes Opensource-Projekt von den Beiträgen anderer. Die Roadmap geht über die Implementierung  weiterer Treiber für etablierte Industrie-Busse wie EtherCAT, ProfiNet etc. über die Implementierung einer grafischen Oberfläche als Plugin für IDE's wie NetBeans oder Eclipse zum effizienteren Entwurf von Elbfisch-Applikationen usw.
Der Dynamik der Entwicklung wollen wir keine Grenzen setzen.
Fühlen Sie sich frei unter www.elbfisch.org zu stöbern. Sie finden dort weitere Code-Beispiele und binaries (Jars) und Sourcen zum herunterladen. 
Vorstellung einer konkreten Industrie-Applikation
Im Rahmen des Kongresses wird eine konkrete Industrie-Applikation vorgestellt, die einige interessante Features von Elbfisch wiederspiegelt und heute in einem Serienprodukt eingesetzt wird.

Bernd Schuster
MSK Gesellschaft für Automatisierung mbH
