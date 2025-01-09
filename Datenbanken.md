# Überblick

Eine Datenbank, auch bekannt als Datenbanksystem, ist eine Software zur Verwaltung elektronischer Daten. Ihre Hauptaufgabe besteht darin, große Datenmengen effizient und dauerhaft zu speichern und bei Bedarf in verschiedenen Formaten bereitzustellen.

Ein Datenbanksystem besteht aus zwei Teilen: dem Datenbankmanagementsystem (DBMS) und den zu verwaltenden Daten, auch Datenbank genannt. Das DBMS organisiert und kontrolliert den Zugriff auf die Daten. Um Daten abzufragen und zu verwalten, bietet ein Datenbanksystem spezielle Sprachen an.

Am häufigsten wird die relationale Datenbank verwendet, bei der ein Datenbankmodell die Struktur der Daten bestimmt.

Der Begriff Datenbank (im Sinne von DBMS und Daten) ist von Datenbankanwendungen zu unterscheiden, welche spezifische Programme sind, die Daten unter Nutzung eines Datenbanksystems verwalten, wie zum Beispiel Auftragsverwaltung oder Kundenverwaltung.

Manchmal werden auch thematisch zusammenhängende Dateien als "Datenbank" bezeichnet, selbst wenn sie nicht von einem Datenbanksystem verwaltet werden, was jedoch nicht korrekt ist.


1. Grundlagen der Datenbanken

    Begriffserklärung: Was ist eine Datenbank und welche Typen gibt es (relationale, NoSQL, etc.)?

    Architektur: Aufbau und Komponenten, z. B. DBMS und Datenbank an sich

2. Relationale Datenbanken

    Datenbankmodell: Tabellen, Zeilen, Spalten, Beziehungen

    Schlüsselkonzepte: Primärschlüssel, Fremdschlüssel, Indizes

    Normalisierung: Normalformen (1NF, 2NF, 3NF) und deren Bedeutung zur Vermeidung von Redundanzen

3. SQL (Structured Query Language)

    Grundlagen: SELECT, INSERT, UPDATE, DELETE

    Joins: INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN

    Abfragen: Aggregatfunktionen (COUNT, SUM, AVG), GROUP BY, HAVING

    Transaktionen: BEGIN, COMMIT, ROLLBACK

    Stored Procedures und Trigger: Was sind sie und wann werden sie verwendet?

4. Datenbankdesign

    ER-Modell: Entity-Relationship-Diagramme, Entitäten, Attribute, Beziehungen

    Design-Fallstricke: Häufige Fehler und deren Vermeidung

5. Verwaltung und Wartung

    Backup und Recovery: Strategien und Tools zur Datensicherung und Wiederherstellung

    Optimierung: Abfrageoptimierung, Indexverwaltung, Performance-Tuning

    Sicherheitskonzepte: Zugriffsrechte, Datenverschlüsselung, Integrität

6. Praktische Anwendungen

    Datenbankanwendungen: Typische Anwendungen wie CRM-Systeme, ERP-Systeme

    Fallbeispiele: Anwendungsfälle und deren Umsetzung, wie z.B. Auftragsverwaltung, Kundenverwaltung.

7. Weitere Ressourcen und Lernmaterialien

    Übungsaufgaben und Prüfungen: Alte Prüfungen und Übungsaufgaben


## Setup

- Installation von XAMPP
- Ports 3306 falls notwendig in der FW enable
- Shell über XAMPP öffnen

![grafik](https://github.com/user-attachments/assets/55926128-e68d-479b-b428-f3a676fc0ac5)



## Befehle











|Befehl|Funktion|Info|Link|
|-|-|-|-|
|mysql --user=root| startet mysql als Admin| ![grafik](https://github.com/user-attachments/assets/a89475f3-cd4a-412b-b483-69706840440c)| Link |
|create database auftrag;|erstellt eine neue database|![grafik](https://github.com/user-attachments/assets/a47eee05-bcc4-4d87-a0c2-25d6bd5ad4ae)|Link|
|show databases;|zeigt alle existierenden databases an|![grafik](https://github.com/user-attachments/assets/f1f6125b-54fe-494b-88a2-b4ab2d0772b7)|Link|
|USE auftrag;|wählt die Datenbank auftrag aus|![grafik](https://github.com/user-attachments/assets/a0b55316-f6a4-4010-ac40-db577470920f)|Link|
|an der Stelle haben wir einen vorgefertigten Datensatz eingespielt||-|Den Datensatz findest du [hier](https://github.com/christiandetert/IHK_FISI_everythinginoneplace/wiki/Datenbanken#datensatz).|
|show tables;|zeigt alle Tabellen im der aktuell ausgewählten database an|![grafik](https://github.com/user-attachments/assets/a5c8efa9-045b-4d06-af62-ef214b3e45cf)|Link|
|select * from Kunde;|Zeigt alle Spalten von Kunde an|![grafik](https://github.com/user-attachments/assets/35b43a9c-3626-4690-bf5a-3ca2dcab7b41)|-|
|select PLZ from Kunde;|Zeigt nur die Einträge in der Spalte "PLZ" von Kunde an|![grafik](https://github.com/user-attachments/assets/a9a86718-a699-48bd-8144-e844cf340c82)|-|
|select KundeNr, PLZ from Kunde;|Zeigt die Einträge der Spalte "KundenNR" & "PLZ" von Kunde zugeordnet an|![grafik](https://github.com/user-attachments/assets/3edc92fb-2b1d-46e0-9d7c-4908d54a2d5a)|-|
|select KundeNr, PLZ from Kunde WHERE PLZ='91257';|Zeigt die Einträge der Spalte "PLZ" an, die ausschließlich den Wert "91257" haben|![grafik](https://github.com/user-attachments/assets/ff3ec52f-c0e0-4ef2-b200-7c232b8b7cd2)|-|
|select KundeNr, PLZ from Kunde WHERE PLZ LIKE '91%';|Zeigt nur Einträge der Spalte "PLZ" an, welche mit der Postleitzahl 91* anfangen|![grafik](https://github.com/user-attachments/assets/5da01a31-1b56-4cd2-840b-9677170e9c79)|-|
|Describe Kunde;|Gibt die Datentypen der database "Kunde" aus|![grafik](https://github.com/user-attachments/assets/c7a5ab00-7084-49fd-95f3-d66b0288076d)|-|
|Describe -> kunde;|Wir benutzen unseren Befehl, lösen allerdings nicht aus sondern halten SHIFT und drücken ENTER und kommen so in das "->" Menü. Das hilft uns im Anschluss die Aktion zu definieren.|![grafik](https://github.com/user-attachments/assets/52c9364d-8894-4e76-92ad-53939435af94)|-|
|insert into kunde (Name, Strasse, PLZ, Ort)-> Values ('Tim', 'Talerstrasse 1', '99999', 'Testhausen');|Wir haben unsere Aktion "insert into Kunde" definiert und die entsprechenden "values" eingetragen. Die Werte werden von Spalte 1 nach hinten durch erstellt.|![grafik](https://github.com/user-attachments/assets/a958dc07-5c1b-4750-81e0-2803f1700fe2)|-|
|Update Kunde Set Ort='Testdorf' where KundeNr=7;|Setzt den Wert "Ort" 'Testdorf' fest für alle Kunden mit der "KundenNr=7". Unbedingt mit WHERE spezifizieren ansonsten verändert der Befehle ALLE ZEILEN in der Spalte.|![grafik](https://github.com/user-attachments/assets/a819b0c1-021f-456b-965e-cd332f584940)|-|
|delete from Kunde where KundeNr=7;|Löscht einen Datensatz.|![grafik](https://github.com/user-attachments/assets/3e50ebcd-d096-4b82-a075-fbd7eff66722)|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|








### Datensatz:

MariaDB [auftrag]> DROP TABLE IF EXISTS kunde;DROP TABLE IF EXISTS rechnung;DROP TABLE IF EXISTS position;DROP TABLE IF EXISTS artikel;CREATE TABLE `artikel` (  `ArtikelNr` int(5) NOT NULL,  `Bezeichnung` varchar(100) NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `artikel` (`ArtikelNr`, `Bezeichnung`) VALUES(1, 'Backstein'),(2, 'Dämmwolle'),(3, 'OSB-Platte'),(4, 'GKB-Platte');CREATE TABLE `kunde` (  `KundeNr` int(11) NOT NULL,  `Name` varchar(50) NOT NULL,  `Strasse` varchar(50) NOT NULL,  `PLZ` char(5) NOT NULL,  `Ort` varchar(50) DEFAULT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `kunde` (`KundeNr`, `Name`, `Strasse`, `PLZ`, `Ort`) VALUES(1, 'Nadine', 'Marktstraße 1', '91257', 'Pegnitz'),(2, 'Emma', 'Finkenweg 1', '91257', 'Pegnitz'),(3, 'Jutta', 'Einsteinstraße 5', '91284', 'Neuhaus an der Pegnitz'),(4, 'Ronja', 'Albertstraße 11', '91284', 'Neuhaus an der Pegnitz'),(5, 'Vanessa', 'Anne-Frank-Straße 55', '91257', 'Pegnitz'),(6, 'Emma', 'Marktplatz 5', '91248', 'Neuhaus');CREATE TABLE `position` (  `PositionNr` int(11) NOT NULL,  `RechnungNr` int(11) NOT NULL,  `ArtikelNr` int(5) NOT NULL,  `Menge` int(5) NOT NULL DEFAULT 1) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `position` (`PositionNr`, `RechnungNr`, `ArtikelNr`, `Menge`) VALUES(1, 1, 1, 5),(2, 1, 2, 10),(3, 2, 3, 4),(4, 2, 4, 2),(5, 3, 4, 100),(6, 3, 3, 50),(7, 4, 1, 10),(8, 5, 2, 5),(9, 6, 1, 1),(10, 6, 2, 10),(11, 6, 3, 50),(12, 6, 4, 20);CREATE TABLE `rechnung` (  `RechnungNr` int(11) NOT NULL,  `RechnungsDatum` date NOT NULL,  `LieferDatum` date DEFAULT NULL,  `Kopftext` varchar(255) DEFAULT NULL,  `KundeNr` int(11) NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `rechnung` (`RechnungNr`, `RechnungsDatum`, `LieferDatum`, `Kopftext`, `KundeNr`) VALUES(1, '2024-07-01', '2024-07-03', 'Vereinbarungsgemäß stellen wir in Rechnung:', 1),(2, '2024-06-26', '2024-07-01', 'Vereinbarungsgemäß stellen wir in Rechnung:', 2),(3, '2024-07-02', '2024-07-03', 'Vereinbarungsgemäß stellen wir in Rechnung:', 3),(4, '2024-07-02', '2024-07-04', 'Vereinbarungsgemäß stellen wir in Rechnung:', 1),(5, '2024-06-25', '2024-07-01', 'Vereinbarungsgemäß stellen wir in Rechnung:', 2),(6, '2024-06-12', '2024-06-26', 'Vereinbarungsgemäß stellen wir in Rechnung:', 5);ALTER TABLE `artikel`  ADD PRIMARY KEY (`ArtikelNr`);ALTER TABLE `kunde`  ADD PRIMARY KEY (`KundeNr`);ALTER TABLE `position`  ADD PRIMARY KEY (`PositionNr`);ALTER TABLE `rechnung`  ADD PRIMARY KEY (`RechnungNr`);ALTER TABLE `artikel`  MODIFY `ArtikelNr` int(5) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;ALTER TABLE `kunde`  MODIFY `KundeNr` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;ALTER TABLE `position`  MODIFY `PositionNr` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=13;ALTER TABLE `rechnung`  MODIFY `RechnungNr` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;COMMIT;





