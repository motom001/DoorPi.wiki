## [DoorPi]

Sektion für generelle Einstellungen von DoorPi

<table>
 <tr><td>Schlüssel</td><td width="100%"><b>is_alive_led</b></td></tr>
 <tr><td>Wert</td><td><i>OutputPin<i></td></tr>
 <tr><td>Vorgabe</td><td> - </td></tr>
 <tr><td></td><td>Setzt <i>OutputPin</i> jede Sekunde high bzw. low, z.B. um eine LED blinken zu lassen.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>eventlog</b></td></tr>
 <tr><td>Wert</td><td><i>Dateiname</i></td></tr>
 <tr><td>Vorgabe</td><td>!BASEPATH!/conf/eventlog.db</td></tr>
 <tr><td></td><td>Eventlog Datenbank Datei in der alle Events aufgezeichnet werden</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>snapshot_path</b></td></tr>
 <tr><td>Wert</td><td>Dateipfad</td></tr>
 <tr><td>Vorgabe</td><td>!BASEPATH!/../DoorPiWeb/snapshots/</td></tr>
 <tr><td></td><td>Legt fest wo Bilder gespeichert werden. Sollte sich im DoorPiWeb Pfad befinden, da die Bilder ansonsten nicht im Webinterface dargestellt werden können.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>number_of_snapshots</b></td></tr>
 <tr><td>Wert</td><td>Anzahl</td></tr>
 <tr><td>Vorgabe</td><td>10</td></tr>
 <tr><td></td><td>Wieviele Bilder gespeichert werden sollen.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>snapshot_size</b></td></tr>
 <tr><td>Wert</td><td><i>Größenangabe<i></td></tr>
 <tr><td>Vorgabe</td><td> 1280x720 </td></tr>
 <tr><td></td><td>Definiert die Bildgröße in den Aktionen <i>take_snapshot</i> und <i>mailto.</i></td></tr>
</table>

## [SIP-Phone]

Einstellungen für den SIP-Client und Anrufe

<table>
 <tr><td>Schlüssel</td><td width="100%"><b>sipphonetyp</b></td></tr>
 <tr><td>Wert</td><td>linphone, dummy, (pjsua)</td></tr>
 <tr><td>Vorgabe</td><td>dummy</td></tr>
 <tr><td></td><td>Wählt die zu verwendende SIP-Implementierung. Da <i>pjsua</i> derzeit nicht vollständig funktioniert, wird <i>linphone</i> empfohlen. Falls kein SIP verwendet werden soll, kann <i>dummy</i> gesetzt werden</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>records</b></td></tr>
 <tr><td>Wert</td><td><i>Dateiname</i></td></tr>
 <tr><td>Vorgabe</td><td> - </td></tr>
 <tr><td></td><td>Dateiname bzw. -pattern für Gesprächsaufzeichnungen. Beispiel: <i>!BASEPATH!/recordings/!LastKey!/%Y-%m-%d_%H-%M-%S.wav</i></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>record_while_dialing</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td><i>False</i></td></tr>
 <tr><td></td><td>Wenn <i>True</i> werden Aufzeichnungen schon beim Gesprächsaufbau begonnen, ansonsten erst nachdem ein Gespräch verbunden ist.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>dialtone</b></td></tr>
 <tr><td>Wert</td><td><i>Dateiname (WAV)</i></td></tr>
 <tr><td>Vorgabe</td><td>!BASEPATH!/doorpi/media/ShortDialTone.wav</td></tr>
 <tr><td></td><td>WAV-Datei die beim Anklingeln abgespielt wird. Falls die Datei nicht existiert aber angegeben ist, wird ein "tuten" generiert und als Datei abgespeichert.</td></tr>
</table>

Die folgenden Parameter beziehen sich auf den sipphonetyp <i>linphone</i>:
### SIP-Einstellungen
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>sipserver_server</b></td></tr>
 <tr><td>Wert</td><td><i>Adresse des SIP-Servers</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Hostname oder IP des SIP-Servers. Wird kein Server angegeben, wird DoorPi im "standalone"-Modus gestartet.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>sipserver_username</b></td></tr>
 <tr><td>Wert</td><td><i>Benutzername</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Benutzername des SIP-Accounts</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>sipserver_password</b></td></tr>
 <tr><td>Wert</td><td><i>Passwort</i></td></tr>
 <tr><td>Vorgabe</td><td><i>username</i></td></tr>
 <tr><td></td><td>Passwort des SIP-Accounts</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>sipserver_realm</b></td></tr>
 <tr><td>Wert</td><td><i>SIP-Realm</i></td></tr>
 <tr><td>Vorgabe</td><td><i>server</i></td></tr>
 <tr><td></td><td>Wird bei den meisten SIP-Anlagen nicht verwendet.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>identity</b></td></tr>
 <tr><td>Wert</td><td><i>SIP-Nickname</i></td></tr>
 <tr><td>Vorgabe</td><td>DoorPi</td></tr>
 <tr><td></td><td>Die vollständige SIP-Identität setzt DoorPi wie folgt zusammen: "<i>identity</i> &lt;sip:<i>username</i>@<i>server</i>&gt;"</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>local_port</b></td></tr>
 <tr><td>Wert</td><td><i>Port</i></td></tr>
 <tr><td>Vorgabe</td><td>5060</td></tr>
 <tr><td></td><td>Port auf dem der SIP-Client lauscht (z.B. für Verbindungen im standalone-Modus)</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>stun_server</b></td></tr>
 <tr><td>Wert</td><td><i>Serveradresse</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>STUN Server (für NAT Informationen)</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>FirewallPolicy</b></td></tr>
 <tr><td>Wert</td><td><i>Policy</i></td></tr>
 <tr><td>Vorgabe</td><td>PolicyNoFirewall</td></tr>
 <tr><td></td><td>siehe [hier](http://pythonhosted.org/linphone/api_reference.html#linphone-firewallpolicy)</td></tr>
</table>

### Gerätekonfiguration
#### Audio
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>capture_device</b></td></tr>
 <tr><td>Wert</td><td>ALSA: <i>Gerätename</i></td></tr>
 <tr><td>Vorgabe</td><td></i>Standardgerät</i></td></tr>
 <tr><td></td><td>Name des ALSA Geräts für den Audioeingang (Mikrofon)<br />
Eine Möglichkeit den Gerätenamen zu bestimmen ist der Aufruf von<br />
<pre>cat /proc/asound/cards | grep ]: | sed 's/.* - //'</pre>
Beispielausgabe:
<pre>bcm2835 ALSA
C-Media USB Headphone Set</pre>
Möchte man in diesem Fall das USB-Gerät verwenden, lautet die Konfigurationszeile:
<pre>capture_device = ALSA: C-Media USB Headphone Set</pre>
</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>playback_device</b></td></tr>
 <tr><td>Wert</td><td>ALSA: <i>Gerätename (vgl. "capture_device")</i></td></tr>
 <tr><td>Vorgabe</td><td><i>Standardgerät</i></td></tr>
 <tr><td></td><td>Name des ALSA Geräts für den Audioausgang</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>audio_codecs</b></td></tr>
 <tr><td>Wert</td><td><i>Liste von Audio Codecs</i></td></tr>
 <tr><td>Vorgabe</td><td>PCMA,PCMU</td></tr>
 <tr><td></td><td>Kommaseparierte Liste von Audio Codecs</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>echo_cancellation_enabled</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td>False</td></tr>
 <tr><td></td><td>Aktiviert Echounterdrückung</td></tr>
</table>

#### Video
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>video_display_enabled</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td>False</td></tr>
 <tr><td></td><td>Aktiviert Video-Übertragung bei ausgehenden Anrufen.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>video_device</b></td></tr>
 <tr><td>Wert</td><td>V4L2: <i>Gerätepfad</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Pfad des V4L kompatiblen Videogeräts, z.B.
<pre>
V4L2: /dev/video0
</pre>
</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>video_size</b></td></tr>
 <tr><td>Wert</td><td><i>Videogröße</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Videoauflösung, mögliche Werte:<br />
1080p, uxga, sxga-, 720p, xga, svga, 4cif, vga, cif, qvga, qcif
</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>video_codecs</b></td></tr>
 <tr><td>Wert</td><td><i>Liste von Video Codecs</i></td></tr>
 <tr><td>Vorgabe</td><td>VP8</td></tr>
 <tr><td></td><td>Kommaseparierte Liste von Video Codecs</td></tr>
</table>

### Anrufeinstellungen
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>call_timeout</b></td></tr>
 <tr><td>Wert</td><td><i>Zeit in Sekunden</i></td></tr>
 <tr><td>Vorgabe</td><td>15</td></tr>
 <tr><td></td><td>Zeit wie lange DoorPi anklingelt</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>max_call_time</b></td></tr>
 <tr><td>Wert</td><td><i>Zeit in Sekunden</i></td></tr>
 <tr><td>Vorgabe</td><td>120</td></tr>
 <tr><td></td><td>Maximale Anrufdauer. Nach Ablauf dieser Zeit legt DoorPi auf.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>ua.max_calls</b></td></tr>
 <tr><td>Wert</td><td><i>Anzahl</i></td></tr>
 <tr><td>Vorgabe</td><td>2</td></tr>
 <tr><td></td><td>Anzahl der gleichzeitig möglichen Anrufe</td></tr>
</table>

## [keyboards]

Definition von keyboards ("Eingabegeräten")

<table>
 <tr><td>Schlüssel</td><td width="100%"><i>Alias</i></td></tr>
 <tr><td>Wert</td><td><i>gpio, piface, filesystem, rdm6300</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>Definiert ein Keyboard vom Typ <i>Wert</i> mit dem Namen <i>Alias</i>. Beispiel:<br>
 <pre>onboardpins = gpio</pre>
 Derzeit stehen folgende Keyboards zur Verfügung:
 <ul>
 <li><tt>gpio</tt>: GPIO Ein-/Ausgänge auf dem Raspberry Pi
 <li><tt>piface</tt>: Ein-/Ausgänge des <a href="http://www.piface.org.uk/products/piface_digital/">PiFace Digital Moduls</a>
 <li><tt>filesystem</tt>: Steuerung von virtuellen Ein-/Ausgängen über Dateien
 <li><tt>rdm6300</tt>: RFID Modul RDM6300 als Eingang
 </ul>
</td></tr>
</table>

## [<i>Keyboardalias</i>_keyboard]
Sektion zur Konfiguration eines vorher unter dem Namen <i>Keyboardalias</i> in <tt>[keyboards]</tt> definierten Keyboards. Die jeweiligen Konfigurationsparameter hängen vom Typ des Keyboards ab.

#### gpio
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>bouncetime</b></td></tr>
 <tr><td>Wert</td><td><i>Zeit in Millisekunden</i></td></tr>
 <tr><td>Vorgabe</td><td>2000</td></tr>
 <tr><td></td><td>Entprellungszeit für Eingänge. Weitere Flankenänderungen werden für den angegebenen Zeitraum ignoriert.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>polarity</b></td></tr>
 <tr><td>Wert</td><td><i>0 / 1</i></td></tr>
 <tr><td>Vorgabe</td><td>0</td></tr>
 <tr><td></td><td>0: VCC am Eingang ist HIGH level<br />1: VCC am Eingang ist LOW level</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>pressed_on_keydown</b></td></tr>
 <tr><td>Wert</td><td><i>True / False</i></td></tr>
 <tr><td>Vorgabe</td><td>True</td></tr>
 <tr><td>Version</td><td>ab 2.4.1.8</td></tr>
 <tr><td></td><td>True: OnKeyPressed Event wird zusammen mit OnKeyDown Event ausgelöst<br />False: OnKeyPressed Event wird zusammen mit OnKeyUp Event ausgelöst</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>mode</b></td></tr>
 <tr><td>Wert</td><td><i>BOARD / BCM</i></td></tr>
 <tr><td>Vorgabe</td><td>BOARD</td></tr>
 <tr><td>Version</td><td>ab 2.4.1.8</td></tr>
 <tr><td></td><td>bestimmt welcher GPIO Modus zur Nummerierung verwendet wird<br /><a href="http://raspberrypi.stackexchange.com/a/12967">What is the difference between BOARD and BCM for GPIO pin numbering?</a></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>pull_up_down</b></td></tr>
 <tr><td>Wert</td><td><i>PUD_DOWN / PUD_UP / PUD_OFF</i></td></tr>
 <tr><td>Vorgabe</td><td>PUD_OFF</td></tr>
 <tr><td>Version</td><td>ab 2.4.1.8</td></tr>
 <tr><td></td><td>bestimmt den GPIO Pull-Up- oder Pull-Down-Widerstand<br /><a href="http://www.gtkdb.de/index_36_2679.html">Raspbian: Pull-Up/Down eines GPIO-Eingangs in Python aktivieren</a></td></tr>
</table>

#### piface
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>bouncetime</b></td></tr>
 <tr><td>Wert</td><td><i>Zeit in Millisekunden</i></td></tr>
 <tr><td>Vorgabe</td><td>2000</td></tr>
 <tr><td></td><td>Entprellungszeit für Eingänge. Weitere Flankenänderungen werden für den angegebenen Zeitraum ignoriert.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>polarity</b></td></tr>
 <tr><td>Wert</td><td><i>0 / 1</i></td></tr>
 <tr><td>Vorgabe</td><td>0</td></tr>
 <tr><td></td><td>0: VCC am Eingang ist HIGH level<br />1: VCC am Eingang ist LOW level</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>pressed_on_keydown</b></td></tr>
 <tr><td>Wert</td><td><i>True / False</i></td></tr>
 <tr><td>Vorgabe</td><td>True</td></tr>
 <tr><td>Version</td><td>ab 2.4.1.8</td></tr>
 <tr><td></td><td>True: OnKeyPressed Event wird zusammen mit OnKeyDown Event ausgelöst<br />False: OnKeyPressed Event wird zusammen mit OnKeyUp Event ausgelöst</td></tr>
</table>

#### filesystem
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>reset_input</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td>True</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>base_path_input</b></td></tr>
 <tr><td>Wert</td><td><i>Verzeichnispfad für virtuelle Eingänge</i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td>In diesem Verzeichnis werden die virtuellen Eingänge mit dem unter InputPins definierten Namen als Datei angelegt und überwacht.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>base_path_output</b></td></tr>
 <tr><td>Wert</td><td><i>Verzeichnispfad für virtuelle Ausgänge</i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td>In diesem Verzeichnis werden die virtuellen Ausgänge mit dem unter InputPins definierten Namen als Datei angelegt und geschrieben.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>pressed_on_keydown</b></td></tr>
 <tr><td>Wert</td><td><i>True / False</i></td></tr>
 <tr><td>Vorgabe</td><td>True</td></tr>
 <tr><td>Version</td><td>ab 2.4.1.8</td></tr>
 <tr><td></td><td>True: OnKeyPressed Event wird zusammen mit OnKeyDown Event ausgelöst<br />False: OnKeyPressed Event wird zusammen mit OnKeyUp Event ausgelöst</td></tr>
</table>

#### rdm6300
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>port</b></td></tr>
 <tr><td>Wert</td><td><i>Linux-Devicename des seriellen Anschlusses</i></td></tr>
 <tr><td>Vorgabe</td><td>/dev/ttyAMA0</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>baudrate</b></td></tr>
 <tr><td>Wert</td><td><i>Baudrate</i></td></tr>
 <tr><td>Vorgabe</td><td>9600</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>dismisstime</b></td></tr>
 <tr><td>Wert</td><td><i>Zeit in Sekunden</i></td></tr>
 <tr><td>Vorgabe</td><td>5</td></tr>
 <tr><td></td><td></td></tr>
</table>

## [<i>Keyboardalias</i>_InputPins]
<table>
 <tr><td>Schlüssel</td><td width="100%"><b><i>Pin</i></b></td></tr>
 <tr><td>Wert</td><td><i>Aktion</i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td>Führt bei der Auslösung von <i>Pin</i> die gewählte <i>Aktion</i> aus.<br />
Für mögliche Aktionen s.u.<br />
Anmerkung: Bei gpio bezieht sich die Nummierung der Pins auf die Stiftleiste.
</td></tr>
</table>

## [<i>Keyboardalias</i>_OutputPins]
<table>
 <tr><td>Schlüssel</td><td width="100%"><b><i>Pin</i></b></td></tr>
 <tr><td>Wert</td><td><i>Alias</i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td>Definiert <i>Pin</i> als Ausgang mit dem Namen <i>Alias</i>.<br />
Anmerkung: Bei gpio bezieht sich die Nummierung der Pins auf die Stiftleiste.
</td></tr>
</table>

## [DTMF]
<table>
 <tr><td>Schlüssel</td><td width="100%"><b><i>Tastenfolge</i></b></td></tr>
 <tr><td>Wert</td><td><i>Aktion</i></td></tr>
 <tr><td>Vorgabe</td><td></td></tr>
 <tr><td></td><td>Führt die angegebene <i>Aktion<i> bei Erkennung der <i>Tastenfolge</i> während eines Gesprächs aus.<br />
Für mögliche Aktionen s.u.</td></tr>
</table>

## [SMTP]

Konfiguration des Mailversands

<table>
 <tr><td>Schlüssel</td><td width="100%"><b>server</b></td></tr>
 <tr><td>Wert</td><td><i>SMTP Hostname/IP</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>port</b></td></tr>
 <tr><td>Wert</td><td><i>SMTP Port</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>need_login</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td>False</td></tr>
 <tr><td></td><td>Aktiviert SMTP Authentifizierung</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>username</b></td></tr>
 <tr><td>Wert</td><td><i>SMTP Benutzername</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>password</b></td></tr>
 <tr><td>Wert</td><td><i>SMTP Password</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td></td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>use_tls</b></td></tr>
 <tr><td>Wert</td><td><i>boolean (True/False)</i></td></tr>
 <tr><td>Vorgabe</td><td>False</td></tr>
 <tr><td></td><td>Aktiviert STARTTLS Verschlüsselung</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>from</b></td></tr>
 <tr><td>Wert</td><td><i>Absender</i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td></td></tr>
</table>

## Aktionen
Der Aufruf von Aktionen erfolgt nach dem Schema

    <Aktion>:<Parameter>

wobei mehrere Parameter durch Komma getrennt werden. Die in [ ] angegeben Parameter sind optional.

<table>
 <tr><td>Aktion</td><td width="100%"><b>call</b></td></tr>
 <tr><td>Parameter</td><td><i>SIP-Adresse</i></td></tr>
 <tr><td></td><td>Ruft die angegebene <i>SIP-Adresse</i> an. Beispiel:
<pre>call:**613</pre></td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>out</b></td></tr>
 <tr><td>Parameter</td><td><i>Output-Pin-Alias,Wert[,Endwert,Zeit in Sekunden[,Interrupt-Pin]]</i></td></tr>
 <tr><td></td><td>Setzt den <i>Output-Pin-Alias</i> auf <i>Wert</i> und optional nach Ablauf der <i>Zeit</i> auf <i>Endwert</i>. Beim Auslösen von <i>Interrupt-Pin</i> wird die Zeit abgebrochen.<br />
Folgendes Beispiel setzt den Output-Pin "Tueroffner" für 3 Sekunden auf 1, anschließend auf 0:
<pre>out:Tueroeffner,1,0,3</pre></td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>os_execute</b></td></tr>
 <tr><td>Parameter</td><td><i>Befehl</i></td></tr>
 <tr><td></td><td>Führt das Systemkommando <i>Befehl</i> aus.<br />
Beispiel
<pre>os_execute:/usr/local/bin/myscript.sh</pre></td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>mailto</b></td></tr>
 <tr><td>Parameter</td><td><i>Empfänger,Betreff,Nachricht,Snapshot(Boolean)</i></td></tr>
 <tr><td></td><td>Sendet eine E-Mail an <i>Empfänger</i> mit der Möglichkeit ein Bild von der Kamera als Anhang hinzuzufügen. </td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>sleep</b></td></tr>
 <tr><td>Parameter</td><td><i>Zeit in Sekunden</i></td></tr>
 <tr><td></td><td>Pausiert für <i>Zeit in Sekunden</i>.</td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>hangup</b></td></tr>
 <tr><td>Parameter</td><td><i>Zeit in Sekunden</i></td></tr>
 <tr><td></td><td>Legt einen Anruf nach Ablauf von <i>Zeit in Sekunden</i> auf.</td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>file_call_value</b></td></tr>
 <tr><td>Parameter</td><td><i>Dateiname</i></td></tr>
 <tr><td></td><td>Initiiert einen Anruf an die in <i>Dateiname</i> hinterlegte SIP-Nummer.</td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>log</b></td></tr>
 <tr><td>Parameter</td><td><i>Nachricht</i></td></tr>
 <tr><td></td><td>Schreibt <i>Nachricht</i> ins Logfile.</td></tr>
</table>
<table>
 <tr><td>Aktion</td><td width="100%"><b>take_snapshot</b></td></tr>
 <tr><td>Parameter</td><td><i>-</i></td></tr>
 <tr><td></td><td>Speichert ein Bild von der Kamera in den gegebenen Ordner. Siehe <i>snapshot_path</i> im [DoorPi] Bereich. Es wird <b>fswebcam</b> benötigt:<br/> <i>sudo apt-get install fswebcam</i></td></tr>
</table>

## [DoorPiWeb]

Dieser Teil beinhaltet die Grundeinstellungen für den doorpi Webserver.

<table>
 <tr><td>Schlüssel</td><td width="100%"><b>ip</b></td></tr>
 <tr><td>Wert</td><td><i>IP Adresse<i></td></tr>
 <tr><td>Vorgabe</td><td>-</td></tr>
 <tr><td></td><td>IP Adresse des Webservers</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>port</b></td></tr>
 <tr><td>Wert</td><td><i>Server Port<i></td></tr>
 <tr><td>Vorgabe</td><td>8080</td></tr>
 <tr><td></td><td>Port Adresse des Webservers</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>indexfile</b></td></tr>
 <tr><td>Wert</td><td><i>Ressource<i></td></tr>
 <tr><td>Vorgabe</td><td>index.html</td></tr>
 <tr><td></td><td>Startseite von DoorPiWeb.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>loginfile</b></td></tr>
 <tr><td>Wert</td><td><i>Ressource<i></td></tr>
 <tr><td>Vorgabe</td><td>login.html</td></tr>
 <tr><td></td><td>Loginseite von DoorPiWeb.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>www</b></td></tr>
 <tr><td>Wert</td><td><i>Pfad<i></td></tr>
 <tr><td>Vorgabe</td><td>!BASEPATH!/../DoorPiWeb</td></tr>
 <tr><td></td><td>Pfad zum DoorPiWeb Ordner.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>online_fallback</b></td></tr>
 <tr><td>Wert</td><td><i>Webadresse<i></td></tr>
 <tr><td>Vorgabe</td><td>http://motom001.github.io/DoorPiWeb</td></tr>
 <tr><td></td><td>Wenn DoorPiWeb nicht erreichbar, wird die aktuelle Webseite von github geladen.</td></tr>
</table>
<table>
 <tr><td>Schlüssel</td><td width="100%"><b>public</b></td></tr>
 <tr><td>Wert</td><td><i>Areaname<i></td></tr>
 <tr><td>Vorgabe</td><td>AREA_public</td></tr>
 <tr><td></td><td></td></tr>
</table>

## Webserver Berechtigungen
Prinzipiell gibt es Nutzer (User) die in Gruppen (Groups) zusammengefasst sind.
Diesen Groups sind Bereiche (AREA) zugeteilt, die lesend oder schreibend (noch offen ob das System bleibt!!) genutzt werden können. Die Bereiche (AREA) sind virtuelle und reale Ressourcen, die sich speziell an der URL unterscheiden. Zunächst sollten zuerst die AREAS definiert werden, damit überhaupt ein Zugriff auf die Webseite von doorpi möglich wird.

Die folgenden Sektionen sind die AREAS die bei der Write/Read Permission angegeben wurden und dienen nur als Beispiel. Jedoch muss immer die AREA_public angegeben werden, damit auf das Webinterface zugegriffen werden kann.

<table>
 <tr><td>Sektion</td><td width="100%"><b>[AREA_public]</b></td></tr>
 <tr><td></td>
 	<td>
 		Wenn keine Berechtigungen notwendig:<br />
 		.*<br />
	 	Ansonsten müssen folgende Resourcen angegeben werden:<br />
	 	/dashboard/bower_components/.*<br />
	 	/dashboard/dist/.*<br />
	 	/dashboard/js/.*<br />
	 	/dashboard/less/.*<br />
	 	/login.html<br />
	 	/favicon.ico<br />
	 </td>
 </tr>
</table>

Dies sind nun Beispiele für weitere AREAS:

<table>
 <tr><td>Sektion</td><td width="100%"><b>[AREA_config]</b></td></tr>
 <tr><td></td>
	 <td>
		/control/config_value_get<br />
	 	/control/config_value_set<br />
	 	/control/config_value_delete<br />
	 	/control/config_save<br />
	 	/control/config_get_configfile</br>
 	</td>
 </tr>
</table>

<table>
 <tr><td>Sektion</td><td width="100%"><b>[AREA_dashboard]</b></td></tr>
 <tr><td></td>
 	<td>/dashboard/pages/.*html</td>
 </tr>
</table>

<table>
 <tr><td>Sektion</td><td width="100%"><b>[AREA_status]</b></td></tr>
 <tr><td></td>
	 <td>
	 	/status<br />
	 	/mirror<br />
 	</td>
 </tr>
</table>

Nachdem die AREAS definiert wurden, können nun Benutzer, Gruppen und die Berechtigungen auf die einzelnen AREAS gesetzt werden.

<table>
 <tr><td>Sektion</td><td width="100%"><b>[User]</b></td></tr>
 <tr><td>Wert</td><td><i>[Benutzername] = [Passwort]</i></td></tr>
 <tr><td>Beispiel</td>
	 <td>
	 	admin = admin1234<br />
	 	doorpi = d00rpI<br />
	 	visitor = visitor<br />
 	</td>
 </tr>
</table>

<table>
 <tr><td>Sektion</td><td width="100%"><b>[Group]</b></td></tr>
 <tr><td>Wert</td><td><i>[GroupName] = [Benutzername1],[Benutzername2],[...]</i></td></tr>
 <tr><td>Beispiel</td>
	 <td>
	 	administrators = admin, doorpi<br />
	 	guests = visitor<br />
	 </td>
 </tr>
</table>

<table>
 <tr><td>Sektion</td><td width="100%"><b>[WritePermission] und [ReadPermission]</b></td></tr>
 <tr><td>Wert</td><td><i>[GroupName] = [AreaName]</i></td></tr>
 <tr><td>Beispiel</td>
	 <td>
	 	[WritePermission]<br />
	 	administrators = dashboard,status,config<br />
	 	[ReadPermission]<br />
	 	guests = dashboard<br />
	 </td>
 </tr>
</table>

## Events
folgt noch