Manchmal ist es sinnvoll mehrere thematisch zueinander gehörende Systemvariablen in einer Custom Komponente zusammenzufassen. Nutzt man z.B. das [Script zur Berechnung des Sonnenstands](http://homematic-forum.de/forum/viewtopic.php?t=17514), dann hat man die beiden Variablen Azimut und Elevation, die gut in einer einzigen Custom Komponente zusammengefasst werden können.
***
Das Grundgerüst für eine nicht aufklappbare Custom Komponente sieht wie folgt aus:
    
    <?php
    
    function Funktionsname($component) {
        return '<div class="hh">'
            . '<div class="pull-left"><img src="../assets/icons/' . $component["icon"] . '" class="icon">' . $component["name"] . '</div>'
            . '<div class="pull-right">'
            . '</div>'
            . '<div class="clearfix"></div>'
        . '</div>';
    }

Zunächst muss der Funktionsname so angepasst werden, dass er dem späteren Namen der Custom Komponente entspricht. Die Regeln für PHP Funktionen müssen eingehalten werden. In diesem Beispiel wird als Funktionsname Sonnenstand gewählt.

    <?php
    
    function Sonnenstand($component) {
        return '<div class="hh">'
            . '<div class="pull-left"><img src="../assets/icons/' . $component["icon"] . '" class="icon">' . $component["name"] . '</div>'
            . '<div class="pull-right">'
            . '</div>'
            . '<div class="clearfix"></div>'
        . '</div>';
    }

Anschießend öffnet man HomeHub und lässt sich die Systemvariablen zeigen.

![HomeHub_1.png](https://raw.githubusercontent.com/braindead1/HomeHub-WebUI_Wiki-Images/master/HomeHub_1.png)


In Google Chrome kann man mit der rechten Maustaste auf den angezeigten Wert für Azimut klicken (in dem Beispielt 279.3 °) und dann den Menüpunkt "Untersuchen" anklicken. Daraufhin wird der Quellcode an der entsprechenden Stelle angezeigt.

![HomeHub_2.png](https://raw.githubusercontent.com/braindead1/HomeHub-WebUI_Wiki-Images/master/HomeHub_2.png)


Den entsprechenden Quellcode fügt man dann in das Grundgerüst ein, so dass es wie folgt aussehen muss. Die 279.3 ° müssen aus dem Quellcode entfernt werden, weil sie ansonsten zunächst angezeigt werden und anschließend mit dem Wert von der CCU ersetzt werden.

    <?php
    
    function Sonnenstand($component) {
        return '<div class="hh">'
            . '<div class="pull-left"><img src="../assets/icons/' . $component["icon"] . '" class="icon">' . $component["name"] . '</div>'
            . '<div class="pull-right">'
                . '<span class="info" data-id="5920" data-component="SysVar" data-datapoint="4" data-unit="°"></span>'
            . '</div>'
            . '<div class="clearfix"></div>'
        . '</div>';
    }

Für Elevation geht man entsprechend vor. 

Am Ende muss das Script so aussehen und als app/Components/custom/Sonnenstand.php abgespeichert werden (ACHTUNG: Dateiname und Funktionsname müssen gleich sein):

    <?php
    
    function Sonnenstand($component) {
        return '<div class="hh">'
            . '<div class="pull-left"><img src="../assets/icons/' . $component["icon"] . '" class="icon">' . $component["name"] . '</div>'
            . '<div class="pull-right">'
                . '<span class="info" data-id="5920" data-component="SysVar" data-datapoint="4" data-unit="°"></span>'
                . '<span class="info" data-id="5919" data-component="SysVar" data-datapoint="4" data-unit="°"></span>'
            . '</div>'
            . '<div class="clearfix"></div>'
        . '</div>';
    }

Anschließend muss die Custom Komponente mit folgenden Zeilen in der Datei app/Config/custom.json eingebunden werden (ACHTUNG: Falls nötig vorher oder nachher Kommas setzen):

    {
      "component": "Sonnenstand",
      "name": "Sonnenstand",
      "icon": "weather_sun.png",
      "append_divider": "true"
    }

Hat alles funktioniert, dann sollte esin HomeHub so aussehen:

![HomeHub_3.png](https://raw.githubusercontent.com/braindead1/HomeHub-WebUI_Wiki-Images/master/HomeHub_3.png)