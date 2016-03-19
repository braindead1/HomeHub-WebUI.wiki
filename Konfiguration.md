HomeHub nutzt für die Konfiguration das JSON Format. JSON bietet den Vorteil, dass es beliebig erweiterbar ist, sich im Code sehr gut verarbeiten lässt und, sofern es ordentlich formatiert ist, auch noch gut vom Menschen gelesen und verändert werden kann.

Damit JSON verarbeitet werden kann, muss es valide sein. Für Einsteiger bietet es sich daher an, einen JSON Editor zu verwenden. Entweder man installiert einen solchen Editor oder man nutzt einen Online Editor wie z. B. <http://jsoneditoronline.org/>

***

Am besten lässt sich die HomeHub Konfiguration anhand eines fiktiven Einfamilienhauses beschreiben:

Im Erdgeschoss gibt es die Räume Wohnzimmer, Esszimmer, Küche und Badezimmer. Das Obergeschoss besteht aus den Räumen Schlafzimmer, Büro und Toilette. Zusätzlich gibt es eine Einfahrt und einen Garten.

Das HomeHub Menü soll wie folgt aufgebaut werden:

* Home
* Erdgeschoss
* Obergeschoss
* Einfahrt
* Garten
* Fenster
* Heizung
* Import

Home soll einen groben Überblick über bestimmte Zustände geben. Die Menüpunkte Erdgeschoss, Obergeschoss, Einfahrt und Garten entsprechen den oben genannten Bereichen des Hauses. Fenster und Heizung zeigen die jeweiligen Komponenten und Import importiert die Komponenten, Programme und Systemvariablen von der CCU.

Um das oben beschriebene Menü zu erzeugen, muss folgendes in die Datei app/Config/categories.json eingetragen werden:

    {
      "categories": [
        {
          "name": "Home",
          "icon": "control_home.png",
          "subcategories": [],
          "append_divider": "true"
        },
        {
          "name": "Erdgeschoss",
          "icon": "control_building_modern_s_okg_eg.png",
          "subcategories": [
            "Badezimmer",
            "Esszimmer", 
            {
              "name": "Küche",
              "display_name": "Küche EG"
            },
            "Wohnzimmer"
          ]
        },
        {
          "name": "Obergeschoss",
          "icon": "control_building_modern_s_okg_og.png",
          "subcategories": ["Büro", "Schlafzimmer", "Toilette"]
        },
        {
          "name": "Einfahrt",
          "icon": "fts_garage.png",
          "subcategories": []
        },
        {
          "name": "Garten",
          "icon": "scene_garden.png",
          "subcategories": [],
          "append_divider": "true"
        },
        {
          "name": "Fenster",
          "icon": "fts_window_2w_open_l.png",
          "subcategories": []
        },
        {
          "name": "Heizung",
          "icon": "sani_heating.png",
          "subcategories": [],
          "append_divider": "true"
        },
        {
          "name": "Import",
          "icon": "edit_settings.png",
          "subcategories": []
        }
      ]
    }

Jede Kategorie hat bis zu vier Merkmale:

* **name**: Der Name der Kategorie wird zum einen im Menü genutzt und zum anderen um die Komponenten zu kategorisieren.
* **icon**: Der Name des Icons, das vor dem Namen im Menü angezeigt wird. Alle verfügbaren Icons befinden sich im Ordner assets/icons.
* **subcategories**: Die Namen der Unterkategorien. Im oben genannten Beispiel sind das die Namen der Räume. Bei Unterkategorien ist es möglich einen Display Namen zu vergeben. 
* **append_divider**: Damit das Menü übersichtlicher wird, ist es möglich etwas Abstand unter einem Menüeintrag zu erzeugen.

***

HomeHub kann Komponenten entweder automatisch über den Komponententyp einer Kategorie zuordnen oder man ordnet einzelne Kanäle, Programme oder Systemvariablen manuell einer Kategorie zu.

Die automatische Zuordnung läuft über die Datei app/Config/mapping.json. Diese Datei sollte nicht angepasst werden. In unserem Beispiel ist z. B. der Komponententyp _HM-Sec-SCo_ dem Menüeintrag Fenster und _HM-CC-RT-DN_ ist dem Menüeintrag Heizung zugeordnet.

Die folgenden Kategorien werden, sofern Sie in der Datei app/Config/categories.json definiert sind, automatisch befüllt:

* Aktoren
* CUxD
* Fenster
* Heizung
* Sender
* Sicherheit
* Wetter
* Programme
* Systemvariablen

Die Komponenten werden beim automatischen Mapping in alphabetischer Reihenfolge sortiert angezeigt. Es ist nicht möglich den Komponenten in HomeHub einen anderen Namen zu geben als den, der in der CCU vergeben wurde.

Über die Datei app/Config/custom.json können Komponenten manuell den in der Datei app/Config/categories.json definierten Kategorien zugeordnet werden. Diese Art der Zuordnung hat die beiden Vorteile, dass es zum einen möglich ist den Komponenten in HomeHub einen anderen Namen zu geben als den in der CCU zugewiesenen. Zum anderen ist es auch möglich, die Komponenten in beliebiger Reihenfolge anzeigen zu lassen.

In der Datei app/Config/categories.json wurde unter anderem das Erdgeschoss mit den Unterkategorien bzw. Räumen Wohnzimmer, Esszimmer, Küche und Badezimmer definiert. Folgendes muss in der custom.json Datei eingetragen werden, um die Unterkategorien zu definieren:

    {
      "custom": {
        "Wohnzimmer": [
          {
            "name": "Wohnzimmer Jalousie:1",
            "icon": "fts_shutter_50.png",
            "display_name": "Jalousie"
          },
          {
            "name": "Wohnzimmer Heizung:4",
            "icon": "sani_heating.png",
            "display_name": "Heizung",
            "append_divider": "true"
          },
          {
            "name": "Wohnzimmer Kugellampe:1",
            "icon": "light_light_dim_100.png",
            "display_name": "Kugellampe"
          }
        ],
        "Küche": [
          {
            "name": "Küche Jalousie:1",
            "icon": "fts_shutter_50.png",
            "display_name": "Jalousie",
            "append_divider": "true"
          },
          {
            "component": "Licht",
            "name": "Licht",
            "icon": "light_light_dim_100.png"
          }
        ],
        "Badezimmer": [
          {
            "name": "Badezimmer Fenster:1",
            "icon": "fts_window_2w_open_l.png",
            "display_name": "Fenster"
          },
          {
            "name": "Badezimmer Heizung:4",
            "icon": "sani_heating.png",
            "display_name": "Heizung"
          }
        ],
        "Esszimmer": [
          {
            "name": "Esszimmer Heizung:4",
            "icon": "sani_heating.png",
            "display_name": "Heizung",
            "append_divider": "true"
          },
          {
            "name": "Esszimmer Stehlampe:2",
            "icon": "light_light_dim_100.png",
            "display_name": "Stehlampe"
          }
        ]
      }
    }

Jede Komponente hat bis zu vier Merkmale:

* **component**: Soll anstatt einer HomeMatic Komponente eine Custom Komponente angezeigt werden, muss hier der Name der Custom Komponente eingetragen werden.
* **name**: Der Name der Komponente, der der Kategorie zugeordnet werden soll.
* **icon**: Der Name des Icons, das vor dem Namen der Komponente angezeigt wird. Alle verfügbaren Icons befinden sich im Ordner assets/icons.
* **display_name**: Der Name, mit dem die Komponente tatsächlich angezeigt werden soll.
* **append_divider**: Damit die Komponenten übersichtlicher werden, ist es möglich etwas Abstand unter einer Komponente zu erzeugen.

Wenn in der Datei app/Config/categories.json eine Kategorie definiert wird, die normalerweise über das Mapping definiert wird, dann werden zunächst die manuell definierten Komponenten angezeigt in der Reihenfolge in der sie in der Datei app/Config/categories.json definiert wurden. Anschließend werden die restlichen Komponenten der automatischen Zuordnung in alphabetischer Reihenfolge angezeigt