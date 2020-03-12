# Tellen algoritme #

Er is bewust gekozen om het algoritme niet "Intensiteiten" te noemen, omdat het aantal lusdetecties wordt geteld en niet de hiervan afgeleide intensiteit.

De werking van het algoritme is redelijk basaal: het aantal keren  dat een detector afvalt binnen de tijdsperiode wordt geteld. Er is één configuratieinstelling die kant filteren op de tijdsduur van het op staan van de detector. Hiermee kunnen jutterende lussen voor het grootste deel worden uitgefilterd. Standaard staat deze instelling op 0,3. Dit houdt in dat detecties met een duur van 0,1 of 0,2 seconden niet worden meegenomen. Zeer snelle fietsers worden hierdoor ook uitgefilterd, maar geeft alsnog een betrouwbaarder beeld dan wanneer jutterende lussen worden meegeteld.

Dit algoritme werkt voor zowel auto- als fietslussen. Voor beide geldt dat de filterinstelling 0,3 als meest geschikt wordt beschouwd.