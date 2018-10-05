Als de harvester goed geinstalleerd is, moeten de volgende dingen ingesteld worden:

1. Onder beheer moet het volgende ingesteld worden
   1. Cron expressie: hoe vaak moeten de bestemmingsplannen ingeladen worden? Gebruik hiervoor bijvoorbeeld http://www.cronmaker.com/
   1. Download map: Bij bestemmingsplannen horen bestanden (plaatjes, documenten, etc). Bij dit veld wordt aangegeven waarnaartoe dit wordt gedownload.
1. Onder harvestjobs kunnen verschillende harvestjobs ingesteld worden. Elke job staat voor een locatie waar een manifest zich bevind. Of minder precies, maar wat praktischer: hier kan de locatie voor de bestemmingsplannen aangegeven worden per gemeente. Dit doen we door op "Toevoegen" te drukken.
    1. Er zijn nu twee smaakjes: een directe url of de applicatie ruimtelijkeplannen.nl laten doorzoeken. Het eerste is alleen van toespassing als de klant deze aanlevert.
        1. Type URL: Directe url. Kies dit als de klant een url aanlevert. Vul de url in bij het tekstveld
        1. Type URL: Ruimtelijke plannen. Kies dit als de klant alle plannen wilt inladen van de gemeente.
             1. Ga naar http://www.ruimtelijkeplannen.nl/web-roi/index/? en zoek de juiste gemeente (=bronhouder) door de naam in te tikken in de zoekbalk bovenin. Er komen nu 1 of meerdere manifest locaties tevoorschijn.
             ![](Pics/RuimtelijkePlannen.png)
             1. Gebruik de url van de manifestlocatie (voor Tynaarlo is dit http://www.ruimtelijkeplannen.nl/web-roi/index/showManifest?organizationId=tynaarlo&striVersion=STRI2008).
        1. Klik op opslaan.

Nu wordt er periodiek (aangegeven bij cron expressie) alle harvestjobs ingeladen.
