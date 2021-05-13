
För att underlätta vid framtida konstruktioner samt demonstrera tankegången under monteringen kommer tips och instruktioner för varje steg här att framföras.

### Montering Ben
Det första steget i monteringen var att sätta samman ett ben, för att testa och sedan förbättra konstruktionen. Alla delar till benet skrevs ut i PETG plast enligt [CAD-modellen](https://github.com/EENX15-21-26/chase/blob/a83d24b74c46aaa89fbeac29613d155d3f1b5a50/CAD). För att motorerna ska passa bättre har "flärpen" skurits bort. Servoarmarna var även för tjocka för att rotera över muttrar m.m och slipades därför ned.

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/printed.jpg" width="290">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/motor.jpg" width="200">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/arm.jpg" width="250">
</p>


**Kalibrera motorerna** 

Innan servoarmarna placeras på motorerna behövs en snabb kalibrering göras, för att se till att 180 graders rotation är möjlig. Motorerna styrs med PWM och kan rotera 180 grader, vilket innebär att det är viktigt att fästa servoarmen så att den stämmer överens med PWM-signalen. Till exempel kan en pulse width som motsvarar maxvinkeln skickas till motorn för att sedan fästa servoarmen i den position som motsvarar maximal rotation. Detta gör att motorns max puls är synkad med servoarmens max position. 

När detta är gjort kan alla delar monterades samman. Vissa hål behövde borras då de krymper när de 3D-printas, vilket bör hållas i åtanke vid design. Hålen som omsluter rören är de som framförallt behöver sitta tight. 



<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/motors.jpg" width="290">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/leg.jpg" width="280">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/legDone1.jpg" width="220">
</p>

Benet blev lite ostabilt i sidled till en början, då glapp mellan skruvar och delarna i knät gjorde att vissa delar kunde "vicka". För att få mer stabilitet måste delarna sitta mer tight och därför gjordes förbättringar på delarna i knät. En cylinder lades till på de små jointsen som omsluter skruven, för att ge mindre utrymme för "vickande". Detta fungerade rätt bra, framförallt eftersom PETG är ett väldigt glatt material med låg friktion vilket gjorde att cylindrarna kunde sitta väldigt tight men ändå röra sig fritt.

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/newPrint.jpg" width="500">
</p>

De komponenter som används vid montering av ett ben:
* Standoffs 25 mm: 4 st
* M4 skruv 16mm: 4 st
* M4 mutter: 4 st
* M3 skruv 20mm: 6 st
* M3 skruv 10mm: 5 st
* M3 skruv 8mm: 2 st
* M3 skruv 8mm runt huvud: 1 st
* M3 mutter: 4 st
* M2 skruv 6mm: 4 st
* M2 mutter: 4 st

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/legDone.jpg" width="500">
</p>

Samma procedur uppres för montering av övriga ben (två ben skall monteras spegelvänt).

OBS!! De mindre delarna i benet behövde eventuellt limmas fast för att inte lossna. Använd superlim, smältlim ger inte tillräckligt fäste.

### Montering ram

För att hålla ramdelarna på plats så de inte glider runt på rören så används inserts för att klämma fast på rören. Insertsen behöver därför lödas fast i de 3d utskrivna delarna. Tänk på att göra hålen mindre än insertsen så de sitter tight när de väl är på plats.

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/inserts.jpg" width="300">
</p>

Efter att alla inserts är lödda och rören är sågade så skall rören igenom ramdelarna. Ramdelarna fästes sedan genom att skruva i skruvar in i hålen där insertsen sitter. När detta är gjort är ramen färdig.

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/ram.jpg" width="400">
</p>

### Sammansättning

För att fästa benen vid ramen fästs den tredje motorn på vardera ben vid motsvarande ramdel. På motsatt ramdel fästs en skruv genom delen som går in i inserten på den stora servo lådan. Nu är samtliga mekaniska delar på plats. Enkortsdator, mikrokontroller, sensorer, batteri och övriga elektriska komponenter är det som kvarstå av monteringen. 

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/sida.jpg" width="450">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/front.jpg" width="370">
</p>


### Elektronik

När de mekaniska darna är monterade och servomotorerna har kalibrerats, kan resten av elektroniken kopplas in. Servomotorerna kopplas till servo drivern, tänk på att koppla i rätt ordning så det stämmer överens med koden. En kondensator kan lödas till på servo drivern för att få jämnare strömförsörjning till servomotorerna.

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/servoDriver.jpg" width="450">
</p>

Raspberry Pi:en och Arduinon fäst på roboten och kopplas samman med en USB sladd. För att se hur kommunikationen mellan enkortsdatorn och mikrontrollern konfigureras, läs [[här|ROS Nodes (WIP)]]. Buck convertern kopplas mellan batteriet och servo drivern. Tänk på att använda sladdar med tillräcklig AWG (tjocklek) för att minska spänningsfall. I projektet användes 12 AWG på sladdarna mellan batteriet, buck och servo driver. Till sist fästs batteriet och IMUn på roboten och konstruktionen är färdig!

<p align="center">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/sid.jpg" width="450">
 <img src="https://github.com/EENX15-21-26/chase/blob/main/images/ovan.jpg" width="205">
</p>
