Jag tänker att allt huseras i olika docker-containers för det är så jag är van att tänka på saker

# Hemsidan

* Flask web-server
* Javascript: React, Redux?
* Något proffs-standardramverk som t.ex. Bootstrap för komponenter
* Prometheus monitoring
* Måste kunna hantera cookies och kontrollera mot spelarprogression för att kunna specialanpassa hemsidan.

# Brevlådan

* Python imap server som tar emot brev, identifierar spelare, arkiverar mejl in i databas
* Extra om den också kan spara vissa attachments när dom är förväntade, så som bilder.

# Berättaren

* Observerar brevlådans databas
* Skapar uppdrag åt `mejlaren` baserat på spelarens progression och brevlådan

# Mejlaren

* Systemd timer i python
* Skickar brev baserat på uppdragsdatabasen / kösystemet
* *HUR* skriver vi berättelsen / vilket slags verktyg behöver vi för att det ska vara hanterbart

# Övervakaren

* Grafana instans för att se spelar-aktivitet var folk eventuellt fastnar etc.

