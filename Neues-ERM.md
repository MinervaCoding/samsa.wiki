# Das neue ERM Modell ohne PERI-Zwänge

## Wesentliche Änderungen:
* Einen verantwortlichen gibt es nur noch über die Rolle "Verantwortlich" und eine entsprechende Resource_allocation auf ebene der Activity
* Die Niederlassung welche das structur_element bearbeitet ergibt sich über den Pfad: Activity->ProcessElement->Department und bildet somit immer die Department(s!) ab die auch tatsächlich etwas tun. Wichtig ist hier nicht über RessourceAllocation und Rolle zu gehen, weil das am User hängt und dessen Department kann sich ändern. 
* Department ist nun Teil einer Niederlassung, inkl. Land etc.
* Komplexität hängt wieder an der Activity wie im ersten Entwurf. Hier wurde nur aus Bequemlichkeit geändert.

## ToDo:
* Entscheiden wo Timestamps notwendig. Kriterium ist multiuser input und Nachvollziehbarkeit. Wo beides nicht auftritt -> keine timestamps sonst immer.


## Link zur Datei

sudo apt install dia

[LInk zur DIA Datei](https://www.dropbox.com/s/n6erlyubxct4jth/samsadb.dia?dl=0)