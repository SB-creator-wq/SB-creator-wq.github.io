<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=007acc&height=120&section=header&text=Automatische%20Hundefuttermaschine&fontSize=34&fontColor=ffffff" alt="Automatische Hundefuttermaschine" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Projekt-Physikprofilseminar-007acc?style=flat-square" alt="Projekt" />
  <img src="https://img.shields.io/badge/Hardware-Arduino%20UNO%20R4%20WiFi-00979D?style=flat-square" alt="Arduino UNO R4 WiFi" />
  <img src="https://img.shields.io/badge/IoT-Blynk-23C48E?style=flat-square" alt="Blynk" />
  <img src="https://img.shields.io/badge/CAD-Tinkercad%20%2F%203D--Druck-555555?style=flat-square" alt="3D-Druck" />
</p>

> **Projektblog · Physikprofilseminar (1. Halbjahr)**  
> Entwicklung einer automatischen Hundefuttermaschine mit Tornillo-Schneckenförderer, 3D-gedruckten Teilen und App-Steuerung über Blynk.

---

## Inhaltsverzeichnis

<details open>
  <summary><strong>Vorwort</strong></summary>

- [Vorwort](#vorwort)
</details>

<details open>
  <summary><strong>August</strong></summary>

- [18.08.2026 – Tag 1: Einführung GitHub](#tag-1-einführung-github--18082026)
- [24.08.2026 – Tag 2: Themasuche](#tag-2-themasuche--24082026)
- [25.08.2026 – Tag 3: Recherche](#tag-3-recherche--25082026)
- [31.08.2026 – Tag 4: Recherche](#tag-4-recherche--31082026)
</details>

<details open>
  <summary><strong>September</strong></summary>

- [01.09.2026 – Tag 5: 3D-Modellierung](#tag-5-3d-modellierung--01092026)
- [07.09.2026 – Tag 6: 3D-Modellierung](#tag-6-3d-modellierung--07092026)
- [08.09.2026 – Tag 7: Einführung in Arduinos](#tag-7-einführung-in-arduinos--08092026)
- [14.09.2026 – Tag 8: Einführung in Arduinos](#tag-8-einführung-in-arduinos--14092026)
- [15.09.2026 – Tag 9: Einführung in Arduinos](#tag-9-einführung-in-arduinos--15092026)
- [21.09.2026 – Tag 10: Einführung in Arduinos](#tag-10-einführung-in-arduinos--21092026)
- [22.09.2026 – Tag 11: Einführung in Arduinos](#tag-11-einführung-in-arduinos--22092026)
- [28.09.2026 – Tag 12: Schaltkreisdesign](#tag-12-schaltkreisdesign--28092026)
- [28.09.2026 – Tag 13: Schaltkreisdesign](#tag-13-schaltkreisdesign--28092026)
</details>

<details open>
  <summary><strong>Oktober</strong></summary>

- [05.10.2026 – Tag 14: Schaltkreisdesign & Prototyp](#tag-14-schaltkreisdesign--prototyp--05102026)
- [05.10.2026 – Tag 15: Schaltkreisdesign & Servo-Steuerung](#tag-15-schaltkreisdesign--servo-steuerung--05102026)
- [26.10.2026 – Tag 16: Forschen und Messdaten sammeln am fertigen Produkt](#tag-16-forschen-und-messdaten-sammeln-am-fertigen-produkt--26102026)
- [27.10.2026 – Tag 17: App-Design](#tag-17-app-design--27102026)
</details>

<details open>
  <summary><strong>November</strong></summary>

- [02.11.2026 – Tag 18: App-Design](#tag-18-app-design--02112026)
- [03.11.2026 – Tag 19: Internetverbindung](#tag-19-internetverbindung--03112026)
- [09.11.2026 – Tag 20: Bluetooth-Verbindung](#tag-20-bluetooth-verbindung--09112026)
- [10.11.2026 – Tag 21: Krank](#tag-21-krank--10112026)
- [16.11.2026 – Tag 22: Verbindung mit Arduino IoT Cloud Remote](#tag-22-verbindung-mit-arduino-iot-cloud-remote--16112026)
- [17.11.2026 – Tag 23: Verbindung mit Blynk (Zwischenstand)](#tag-23-verbindung-mit-blynk-zwischenstand--17112026)
- [23.11.2026 – Tag 24: Wechsel zu Blynk](#tag-24-wechsel-zu-blynk--23112026)
- [30.11.2026 – Tag 25: Verbesserung der Blynk-Verbindung](#tag-25-verbesserung-der-blynk-verbindung--30112026)
</details>

<details open>
  <summary><strong>Dezember</strong></summary>

- [06.12.2026 – Tag 26: Das Ende vom Projekt](#tag-26-das-ende-vom-projekt--06122026)
</details>

---

## Vorwort

Willkommen zu unserem Blog über unser Physikprofilseminar-Projekt. Im ersten Halbjahr haben wir versucht, eine automatische Hundefuttermaschine so gut zu bauen, wie es unsere Möglichkeiten erlauben.

## Tag 1: Einführung GitHub – 18.08.2026

Am zweiten Schultag beziehungsweise in der ersten Profilseminarstunde haben wir uns in Zweiergruppen zusammengefunden und begannen, uns in GitHub einzuarbeiten. Heute haben wir auch schon einmal angefangen, uns Gedanken über unser Thema zu machen. Gerade schwanken wir zwischen einem Gimpel und einer automatischen Hundefuttermaschine.

## Tag 2: Themasuche – 24.08.2026

Am zweiten Projekttag haben wir uns für das Thema einer Hundefuttermaschine entschieden. Nachdem wir mehrere professionelle Designs angeschaut haben, entscheiden wir uns für ein Tornillo-System, bei dem eine Schraube das Futter „rausdreht“. Den Tornillo und das Gehäuse nehmen wir von @maxilar20 bei [Printables](https://www.printables.com/model/144105-iot-screw-dog-feeder/files). Wir erweitern dieses Design mit einem selbst designten Trichter und einem App-System, mit dem wir die Futterausgabe fernsteuern können.

## Tag 3: Recherche – 25.08.2026

Heute haben wir uns über die Bauteilauswahl Gedanken gemacht. Nach längerer Recherche benötigen wir:

<ul>
  <li>Arduino UNO R4 WiFi</li>
  <li>MG996R Servo</li>
  <li>DS3231 RTC-Modul</li>
  <li>HC-SR04</li>
</ul>

Der Arduino UNO R4 WiFi bietet uns hierbei perfekt die ferngesteuerte App-Nutzung. Wir haben uns außerdem noch einen Sensor rausgesucht, den wir als Pfotensensor für den Hund nutzen wollen. Diese Idee haben wir erstmals vom Creator EAZYTRONIC im Video [auf YouTube](https://www.youtube.com/watch?v=dUB3-fEq5ss) bekommen. Bis jetzt sind wir jedoch nicht sicher, ob dieser Sensor im endgültigen Design bleiben wird.

## Tag 4: Recherche – 31.08.2026

Heute haben wir die Teile bestellt und bei weiterer Recherche noch einen interessanten Artikel gefunden ([Katzenfütterungsautomat mit Arduino-Mikrocontroller auf heise online](https://www.heise.de/ratgeber/Katzenfuetterungsautomat-mit-Arduino-Mikrocontroller-4663149.html)). Das Design mag zwar auf den ersten Blick nicht ähnlich wirken, nutzt jedoch trotzdem ein ähnliches Schneckendesign und hilft uns als weitere Inspiration.

## Tag 5: 3D-Modellierung – 01.09.2026

Heute haben wir ein Tinkercad-Konto erstellt, unseren Tornillo eingefügt und ihn gedruckt.

<img src="Schraube.png" alt="3D-Modell des Tornillos in Tinkercad" />
<img src="Schraube2.jpeg" width="400" style="transform: rotate(180deg);" alt="Gedruckter Tornillo" />

Das Ergebnis ist ziemlich zufriedenstellend, nur am Boden des Tornillos hatte der 3D-Drucker Probleme mit der Rundung. Gerade müssen wir noch überlegen, wie wir das beim Endprodukt vermeiden.

## Tag 6: 3D-Modellierung – 07.09.2026

Heute drucken wir das Gehäuse des Tornillos in 0,5-facher Größe.

<img src="base.png" alt="3D-Modell des Gehäuses" />
<img src="gedrucktebase.jpg" alt="Gedrucktes Gehäuse des Tornillos" />

Das Gehäuse ist sehr gut herausgekommen und passt perfekt mit dem Tornillo zusammen, obwohl die Rundungen von diesem nicht perfekt geworden sind.

## Tag 7: Einführung in Arduinos – 08.09.2026

Heute sind die Teile angekommen und wir haben angefangen, uns mit der Programmiersprache und dem Aufbau eines Arduinos zu beschäftigen. Videos, die uns dabei halfen, waren [dieses Video](https://www.youtube.com/watch?v=CQPTF6WixiA) und [dieses Video](https://www.youtube.com/watch?v=_W60alHOtqA) auf YouTube.

## Tag 8: Einführung in Arduinos – 14.09.2026

Heute haben wir uns weiterhin mit der Programmiersprache und der Verkabelung beschäftigt. Wir haben außerdem weitere Videos angesehen, wie zum Beispiel [diesen Videokurs auf YouTube](https://www.youtube.com/watch?v=kTUAoJMcCEc).

## Tag 9: Einführung in Arduinos – 15.09.2026

Heute haben wir unser Verständnis der Programmiersprache gefestigt und in [diesen Videokurs auf YouTube](https://www.youtube.com/watch?v=kTUAoJMcCEc) reingeschaut.

## Tag 10: Einführung in Arduinos – 21.09.2026

Auch diese Woche beschäftigen wir uns mit dem Erlernen der Programmiersprache und werden den restlichen Videokurs ansehen.

## Tag 11: Einführung in Arduinos – 22.09.2026

Heute haben wir uns den restlichen Videokurs weiter angesehen und uns im [Arduino Forum](https://forum.arduino.cc/t/servo-nach-bestimmter-zeit-ansteuern/262647/5) zur Zeitsteuerung eingelesen.

## Tag 12: Schaltkreisdesign – 28.09.2026

Da wir nun schon ein eher fundiertes Verständnis von Arduinos und ihrer Programmiersprache haben, haben wir uns in Tinkercad am Schaltkreisdesign versucht.

## Tag 13: Schaltkreisdesign – 28.09.2026

Heute haben wir das Tinkercad-Modell weiterentwickelt und uns Powerbanks angeschaut, um zu sehen, ob wir unser Projekt über Batterie laufen lassen können.

## Tag 14: Schaltkreisdesign & Prototyp – 05.10.2026

Heute war eigentlich geplant, den fertigen 3D-Druck und den Arduino zusammenzuführen. Da das Filament aber beschädigt geliefert wurde, haben wir heute erstmal den kleinen Prototypen genutzt und mit dem Programmieren angefangen.

## Tag 15: Schaltkreisdesign & Servo-Steuerung – 05.10.2026

Heute haben wir den Arduino programmiert und es geschafft, ihn auf Knopfdruck den Servo drehen zu lassen.

## Tag 16: Forschen und Messdaten sammeln am fertigen Produkt – 26.10.2026

Heute haben wir den fertigen 3D-Druck genutzt, um schon einmal erste Zeitmessdaten zu sammeln, damit wir wissen, wie lange der Motor ungefähr laufen muss.

<img src="IMG_0876.jpg" alt="Messaufbau mit dem fertigen 3D-Druck" />

## Tag 17: App-Design – 27.10.2026

Nachdem wir gestern unsere ersten Messdaten bekommen haben, konnten wir heute an App-Design und Programmierung arbeiten, die später alle Werte kontrollieren.

## Tag 18: App-Design – 02.11.2026

Heute haben wir mit dem Coden der App angefangen und schon einmal die ersten Variablen festgelegt.

## Tag 19: Internetverbindung – 03.11.2026

Heute haben wir es geschafft, den Arduino mit dem Internet zu verbinden.

## Tag 20: Bluetooth-Verbindung – 09.11.2026

Heute habe ich versucht, den Arduino R4 WiFi mit Bluetooth zu verbinden, um ihn später über die Arduino Cloud zu steuern.

## Tag 21: Krank – 10.11.2026

Krankheitsbedingt heute kein Fortschritt am Projekt.

## Tag 22: Verbindung mit Arduino IoT Cloud Remote – 16.11.2026

Wir haben heute versucht, den Arduino R4 WiFi mit der Arduino IoT Cloud Remote zu verbinden, um ihn später über das Internet zu kontrollieren. Morgen müssen wir weiter an der Verbindung basteln.

## Tag 23: Verbindung mit Blynk (Zwischenstand) – 17.11.2026

Heute sind wir mit der Verbindung weitergekommen, aber sie ist noch nicht fertig.

## Tag 24: Wechsel zu Blynk – 23.11.2026

Wir verbinden den Arduino R4 WiFi nun mit Blynk anstatt der Arduino Cloud, da Blynk uns mehr Features bietet. Heute haben wir das Basismodell unserer App mit Blynk zum Laufen gebracht, danach haben wir uns weiter mit dem Design beschäftigt und versucht, den Code durch Hinweise und Anmerkungen verständlicher zu machen.

## Tag 25: Verbesserung der Blynk-Verbindung – 30.11.2026

Heute haben wir versucht, einen Schieberegler einzubauen, mit dem man die Futtermenge ändern kann. Wir haben Fortschritte gemacht, müssen aber noch Messungen für die jeweilige Grammanzahl an Futter vornehmen.

## Tag 26: Das Ende vom Projekt – 06.12.2026

Morgen müssen wir das Projekt abgeben. Wir haben es geschafft, die Blynk-Verbindung über den Code:

```cpp
#define BLYNK_TEMPLATE_ID "DEINE_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "DEIN_TEMPLATE_NAME"
#define BLYNK_AUTH_TOKEN "DEIN_AUTH_TOKEN"

```
,zu erreichen. Wir konnten zusätzlich den Slider einbauen der nun aber nur die Zeit in der sich der Servo dreht kontrolliert. Wir konnten auch Zeitstempel einfügen über die man den Servo zu bestimmten Zeitpunkten drehen lassen kann.

Alles in allem ist unser Projekt nicht perfekt, aber eine gute Beta. Der Code mit Anmerkungen und alle 3D-Druck Dateien sind in unserem Produkt-Website Repository zu finden.

