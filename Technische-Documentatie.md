# Technische Documentatie

In deze sectie vind je alle belangrijke technische informatie over het Color Sorting Machine project. Dit helpt nieuwe teamleden om snel inzicht te krijgen in de werking en opbouw van het project.

## 1. Programmeertaal en omgeving  
- Het project is ontwikkeld in **C++** met gebruik van de **Arduino IDE**.  
- Voor het programmeren van de Arduino-boards en het uploaden van code wordt de Arduino-software gebruikt.

## 2. Hardware  
- **Alle hardware is compleet gebouwd in de machine.**  
- Dit omvat:  
  - **Arduino Board:** Het centrale onderdeel dat de sensor en motoren aanstuurt.  
  - **Kleursensor:** Detecteert de kleur van de objecten op de lopende band.  
  - **Stappenmotoren:** Twee stappenmotoren zorgen voor de beweging van de band en het sorteermechanisme.  
  - **Overige componenten:** Knoppen voor start/stop en indicator-LEDs.

## 3. Softwarestructuur  
- De code is verdeeld in verschillende bestanden, elk met een eigen taak:  
  - `colourSortingMachine2AHSkittles.ino`: Het hoofdprogramma dat de algemene werking regelt.  
  - `colorSensorControl.ino`: Beheer van de kleursensor en het uitlezen van kleurwaarden.  
  - `stepperMotor1Control.ino` en `stepperMotor2Control.ino`: Besturing van de twee stappenmotoren.  
- De code maakt gebruik van Arduino-libraries voor het aansturen van sensoren en motoren.

## 4. Tools  
- **Arduino IDE:** Voor het schrijven, compileren en uploaden van de code.  
- **Trello:** Voor projectmanagement en taakverdeling.  
- **GitHub:** Voor versiebeheer en samenwerking aan de code.

## 5. Belangrijke bestanden  
- Zorg dat je altijd de meest recente versies van deze bestanden gebruikt en dat ze goed gedocumenteerd zijn.  
- Commentaar in de code helpt bij het begrijpen van de functies en modules.

---

Door deze technische documentatie te gebruiken, kan een nieuw team snel aan de slag met het project en begrijpen hoe alles in elkaar zit.
