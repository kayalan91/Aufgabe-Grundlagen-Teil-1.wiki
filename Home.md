# **Welcome to the Aufgabe-Grundlagen-Teil-1 wiki!**

1.Erklären Sie die fünf wesentlichen Elemente des frühen Web, die immer noch die Kernelemente des Modernen Web sind!

Uniform Resource Locator (URL) um eine Ressource eindeutig im WWW zu identifizieren
Hypertext Transfer Protocol (HTTP) um zu beschreiben wie das Request-Response Paradigma funktioniert
Web Server Software um auf HTTP Requests zu antworten
Hypertext Markup Language (HTML) um Dokumente zu publizieren
Ein Browser um HTTP Requests über URLs abzusetzen und die HTTP Response (HTML) zu rendern

2.Beschreiben Sie Vor- und Nachteile von Browser-basierten Anwendungen im Vergleich zu installierten Anwendungen!

Web apps vorteile

Erreichbar von jedem Computer mit Internet
Nutzbar mit verschiedenen Systemen und Browsern
Nur der Server muss bei Updates aktualisiert werden
Zentralisierter Datenspeicher

Nachteile

Aktive Internetverbindung vorausgesetzt
Sicherheitsbedenken
Webseiten sehen nicht auf jedem Browser gleich gut aus

3.Was versteht man unter dem Begriff Request for Comments (RFC)?

Beinhaltet eine Liste mit alle Internet-Protokollen, Webstandards und Konzepte des WWW.

      * Informational
      * Experimental
      * Proposed Standard
      * Draft Standard (Begutachtung von mindestens zwei unabhängigen Implementierungen)
      * Standard (offizieller Standard)
      * Historic

4.Was versteht man unter dem Client/Server Paradigma der Interaktion? Wie ist es vom peer-to-peer Paradigma abzugrenzen?

req-res

Ein Client ist ein Kommunikationspartner, der über einen Browser Requests zu bestimmten Ressourcen an einen bestimmten Server absendet und dessen Responses entgegennimmt. Ein Client kann auch ein Script sein, das Daten von einem Server abfragt und gegenüber diesem als Client agiert. 

Der Server dient zum Hosting von Web Apps, Speichern von Programmdaten etc. Da ein Server viele Client Requests zu verarbeiten hat muss er genügend Leistung besitzen. Zentrale Aufgabe ist das Lauschen auf Anfragen und deren Beantwortung. In der Response können auch zusätzliche Daten wie Antwortcodes, Cookies enthalten sein

p2p

Im Peer to Peer Modell können Netzwerkkomponenten untereinander gleichberechtigt Daten austauschen. Jeder Peer agiert als Client und gleichzeitig als Server, indem er Informationen hoch- und herunterladen kann. Kein Kommunikationspartner muss 24/7 online sein. 

5.Beschreiben Sie Aufbau und Rolle des Uniform Ressource Locator!

Der Uniform Ressource Locator gibt ein Schema an wie ein Client einen Server nach einer Ressource fragt. Die URL besteht aus zwei notwendigen Komponenten: Das Protokoll für die Verbindung und die Domain (IP) zu der verbunden werden soll. Optionale Komponenten sind der Pfad, der Port, ein Query String und der Fragment Identifier.

 

Im Protokoll-Teil der URL tauchen viele Protokolle der Anwendungsebene auf, etwa FTP oder HTTP.

Der Domain-Teil identifiziert den Server, vom dem Ressourcen abgerufen werden.

* Im Port-Teil kann ein anderer Port als standardmäßig von IANA definiert angegeben werden. Der Standard für FTP ist Port 21 und für HTTP Port 80.

* Im Pfad-Teil wird angegeben, welcher Ordner oder welche Datei angefragt werden soll. Auf Apache Servern erhält man üblicherweise die index.html oder index.php zurück, wobei Windows Server teilweise eine Default.html oder Default.aspx zurückliefern.

* Der Query String erlaubt es Informationen über die URL zu versenden, beispielsweise User-Input als key-value Pair, eingeleitet durch ? und getrennt durch & (?username=john&password=abcdefg).

* Der Fragment-Teil dient dazu zu einem bestimmten Teil einer Webseite zu springen. Dies wird meist bei Seiten mit viel Inhalt verwendet, in Kombination mit “back to top” Links um zum Seitenheader zu springen (#jumptocontent).

6.Was versteht man unter dem Begriff Ressource?

Unter dem Begriff Ressource können im Kontext der Web Entwicklung unterschiedliche Dinge verstanden werden. Zum einen ist eine Ressource alles, was über eine URL angefordert werden kann (Stylesheets , Images, Scripts ….)  bzw jede Entität , die benannt werden kann. Eine Ressource (z.B ein Warenkorb eines Onlineshops) kann dann in HTML dargestellt werden. Zum anderen können auch technische Ressourcen wie beispielsweise Rechenzeit oder Bandbreite gemeint sein.

7. Was versteht man unter URL, URN, URI?

Eine URI identifiziert eine Ressource. eine HTML-Seite kann die Repräsentation einer Ressource sein.

IRI- Internationalized Ressource Identifier (URI für Internet außerhalb von westlichen Zeichensätzen)  

URN - Uniform Resource Name , URI mit “urn” als Schema, dient zur dauerhaften Bezeichnung einer Ressource und wird bei einem urn-Dienst hinterlegt. Genutzt werden URNs z.B zum archivieren von akademischen Arbeiten oder Büchern. 
Beispiel:    urn:isbn:3827370191 
(Schema:Art der Information:Information)

Verweist i.d.R auf nicht im Internet abrufbare Ressourcen

Man unterscheidet zwischen einem Bezeichner und dem Bezeichneten , etwas Bezeichnetes kann ein Gebäude wie der Eifelturm sein , eine Bezeichnung ist die Repräsentation von etwas bezeichnetem beispielsweise der Website über den Eifelturm.

URI (Oberbegiff): 

 

Uniform: vereinheitlicht unterschiedliche Ressourcen-Identifikationen, die nach einheitlichem Schema aufgebaut sind

Ressource

Identifier: eindeutige Unterscheidung der Ressourcen voneinander

 

inkludiert: URL (Adresse auf Ressource)

URN: (Bennungsschema, z.B. ISBN)

IRI: Internationalized Ress. Ident. Andere Zeichensätze verwenden

8.Was ist die Rolle und sind die Vorteile des Domain Name System?

Durch das DNS wird einer IP-Adresse ein Domain-Name zugewiesen, sodass man sich die URL zu einer Ressource leichter merken kann. Durch die Separierung des Domain Namen von dem Standort der IP-Adresse kann eine Ressource ohne Unterbrechung ihres Service den Standort wechseln. 

Domain-Namen repräsentieren eine Hierarchie, wobei der rechte äußere Teil näher an der root ist. Alle Domain-Namen haben mindestens eine Top-level domain (TLD) und eine second-level domain (SLD). Viele Webseiten haben auch eine Third-level www-domain und eine fourth-level subdomain. 

Unterscheidung der TLDs

Generic top-level domain: .com, .net, .org
Country code top-level domain: .us, .uk, .to
.apra (für reverse dns lookups genutzt, domain-name zu einer IP finden)

Damit Domain-Namen international in den jeweiligen Sprachen mit ihren Sonderzeichen genutzt werden können wurde der Internationalized Top-Level Domain-Name (IDN) eingeführt. Zuvor war man auf die Zeichen A-Z, 0-9 und den Bindestrich beschränkt.

Die Registrierung eines Domain-Namens wird von Domain-Name Registraren verwaltet. Diese erhalten die Berechtigung wiederum von i oder Country Code Top-Level Registrys. Die ICANN verwaltet heute alle Top-Level Domains, akkreditiert Registrare und ist für viele weitere Funktionen des DNS zuständig.


9.Beschreiben Sie die wesentlichen Schritte des domain name address resolution process!

Definition: Der Browser benötigt die IP-Adresse um die Ressourcen einer Webseite abzurufen. Anhand der DNS Address Resolution kann dies erfolgen. 

Der User sendet im Browser einen Request an einen bestimmten Domain-Namen. Wenn der Browser die IP zu der Domain im Cache hat erfolgt ein direkter Request den Webserver. 


Wenn der Browser die IP nicht kennt wird der DNS Resolver des Betriebssystems befragt, welcher einen Cache von oft besuchten Domains besitzt. Dieser gibt die IP-Adresse der gewünschten Webseite an den Browser zurück.


Kennt der DNS Resolver die IP auch nicht wird der DNS Server vom Provider befragt bzw. dessen IP in den Netzwerkeinstellungen hinterlegt ist. Dieser besitzt mehr Informationen über Domain/IP Paare. Ist die IP zu der gesuchten Domain in dem Cache wird dem DNS Resolver geantwortet der die IP an den Browser weitergibt.


Wenn der lokale DNS Server die IP der Domain nicht im Cache hat, wird der jeweilige top-level domain name server befragt (z.B. .com). Kennt der lokale DNS Server die Adresse des geeigneten TLD name server wird dieser nach der IP zu der gewünschten Domain befragt. Die Adresse des TLD name servers wird für spätere Anfragen im Cache gespeichert und die IP an den DNS Resolver weitergegeben. 


Wenn der lokale DNS Server die Adresse des top-level domain name servers nicht kennt muss der root name server befragt werden, welche die Adresse der TLD name server speichert. Nachdem der lokale DNS Server die Adresse des jeweiligen TLD name servers erhalten hat kann dieser nach der IP zu der Domain befragt werden. Die Adresse des TLD name servers wird für spätere Anfragen im Cache gespeichert und die IP an den DNS Resolver weitergegeben.

10.Wie viele request Operationen werden zum Anzeigen einer einzelnen Web Seite ausgeführt?

Der Browser fragt zunächst die HTML Seite ab und parsed das erhaltene HTML nach weiteren Ressourcen wie Bildern, Stylesheets, Scripts. Somit kann eine einzelne Webseite viele HTTP Requests absetzen und Responses erhalten. 


11. Erklären Sie den Unterschied zwischen statischen und dynamischen Web Seiten!

Statisch

Einfaches Request-Response einer Repräsentation der angeforderten Ressource
Webseite wird einmalig erstellt und nicht oft aktualisiert
Sieht für alle User zu jeder Zeit gleich aus

Dynamisch

Programme auf dem Webserver generieren dynamischen Content, lesen Daten aus Datenbanken und kommunizieren mit anderen Webservern
HTML Output wird dynamisch generiert und sieht unter Umständen für verschiedene User unterschiedlich aus

12.Erklären sie die Begriffe Anwendungslogik und Präsentationslogik!

Unter Anwendungslogik versteht man den Teil einer verteilten Anwendung, der Objekte der realen Welt abbildet und implementiert, wie diese Objekte miteinander interagieren. Hier wird außerdem festgehalten, wer auf Objekte zugreifen darf. 

Bsp. AWL: 

online banking anwendungen: objekte konto, vertrag, kunde. programme repräsentieren was wer wie auf objekten machen kann (überweisung von konto oder nicht? > kreditrahmen). logik im kern der anwendung, die das wesen des geschäftes ausmacht

Die Präsentationslogik beschreibt, wie die Objekte der Anwendungslogik mit ihren Interaktionsmöglichkeiten für den Nutzer dargestellt werden. Hier wird z.B Position , Farbe , Font usw.. der Nutzerschnittstelle spezifiziert. Damit ist nicht direkt das Rendering gemeint.

Oft gibt es unterschiedliche Präsentationslogiken für die gleiche Anwendungslogik, falls z.B eine Onlinebanking Anwendung auf verschiedenen Endgeräten verändert angezeigt werden soll. 

Bekannte Frameworks zur Realisierung einer solchen Softwarearchitektur sind SPRING(Java) , Symphony(PHP) , Backbone JS. Heutzutage werden diese Logiken nicht mehr ausschließlich serverseitig ausgeführt. 

Bsp PL:

art und weise wie dem nutzer angezeigt wird, wie der kontostand ist (tabelle, negative zahlen rot, welcher hintergrund, welche font, bilder? -> wie stellt sich die anwendung dem nutzer dar?)

 

wichtig: beide arten in einer guten architektur klar getrennt weil sie unterschiedlich sind. schönheit der architektur muss erhalten bleiben, auch praktische gründe weil eine anwendungslogik unterschiedliche präsentationslogiken besitzen kann (browser, app). 

AWL sollte gleiche sein und nur einmal kodiert aber unterschiedliche PL

Trennung: Frameworks, z.B. Java Spring Framework, PHP: Symfony, JS: Backbone

 

präsentationslogik nicht auf dem Client, nur auf dem Server. Client macht nur das Rendering einer voll spezifizierten darstellung in html. 

 

Logik auf Client oder Server? 

 

Apps: Präsentationslogik und manchmal Anwendungslogik -> verteilte AWL. App verwaltet z. B. Informationen des Nutzers. Auf dem Server hat man auch AWL. 

Auch im Browser über JS teilweise AWL realisiert. 

 

Aspekte: Leistungsfähigkeit der Clients. schnelle Reaktionsfähigkeit.


13.Erklären Sie das Konzept der HTTP Status Codes!

Statuscodes werden von dem Server im Response Header gesendet und beschreiben den Status des Requests. 

* 2xx – Request erfolgreich
* 3xx – Ressource verschoben
* 4xx – Clientfehler
* 5xx – Serverfehler


14.Was versteht man unter einem Servlet?

Ein Servlet ist ein meist in Java geschriebenes Programm , das zur Erledigung einer speziellen Aufgabe geschrieben ist. Beispielsweise könnte ein Servlet dynamisch eine HTML Seite generieren , die basierend auf Daten eines HTTP-Request Content im HTML Dokument verändert. 

Servlets werden in einem sog. Webcontainer verwaltet und ausgeführt. Der Webcontainer stellt die Laufzeitumgebung für Servlets dar, er kümmert sich um das Laden und Löschen der Servlet-Objekte, wobei die Anfragen dazu vom Server gesendet werden. Wenn ein Server ein Servlet über eine URI anfragt, wird geprüft ob bereits eine Instanz davon aktiv ist, ansonsten wird eine Instanziierung durchgeführt. Der Webcontainer kann auf dem Webserver selbst ausgeführt werden, oder aber auf weitere Server ausgelagert werden