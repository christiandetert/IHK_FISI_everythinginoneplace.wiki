# Überblick

Eine Datenbank, auch bekannt als Datenbanksystem, ist eine Software zur Verwaltung elektronischer Daten. Ihre Hauptaufgabe besteht darin, große Datenmengen effizient und dauerhaft zu speichern und bei Bedarf in verschiedenen Formaten bereitzustellen.

Ein Datenbanksystem besteht aus zwei Teilen: dem Datenbankmanagementsystem (DBMS) und den zu verwaltenden Daten, auch Datenbank genannt. Das DBMS organisiert und kontrolliert den Zugriff auf die Daten. Um Daten abzufragen und zu verwalten, bietet ein Datenbanksystem spezielle Sprachen an.

Am häufigsten wird die relationale Datenbank verwendet, bei der ein Datenbankmodell die Struktur der Daten bestimmt.

Der Begriff Datenbank (im Sinne von DBMS und Daten) ist von Datenbankanwendungen zu unterscheiden, welche spezifische Programme sind, die Daten unter Nutzung eines Datenbanksystems verwalten, wie zum Beispiel Auftragsverwaltung oder Kundenverwaltung.

Manchmal werden auch thematisch zusammenhängende Dateien als "Datenbank" bezeichnet, selbst wenn sie nicht von einem Datenbanksystem verwaltet werden, was jedoch nicht korrekt ist.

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
|show tables;|zeigt alle Tabellen im der aktuell ausgewählten database an|![grafik](https://github.com/user-attachments/assets/a5c8efa9-045b-4d06-af62-ef214b3e45cf)|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|
|-|-|-|-|


### Datensatz:

MariaDB [auftrag]> DROP TABLE IF EXISTS kunde;DROP TABLE IF EXISTS rechnung;DROP TABLE IF EXISTS position;DROP TABLE IF EXISTS artikel;CREATE TABLE `artikel` (  `ArtikelNr` int(5) NOT NULL,  `Bezeichnung` varchar(100) NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `artikel` (`ArtikelNr`, `Bezeichnung`) VALUES(1, 'Backstein'),(2, 'Dämmwolle'),(3, 'OSB-Platte'),(4, 'GKB-Platte');CREATE TABLE `kunde` (  `KundeNr` int(11) NOT NULL,  `Name` varchar(50) NOT NULL,  `Strasse` varchar(50) NOT NULL,  `PLZ` char(5) NOT NULL,  `Ort` varchar(50) DEFAULT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `kunde` (`KundeNr`, `Name`, `Strasse`, `PLZ`, `Ort`) VALUES(1, 'Nadine', 'Marktstraße 1', '91257', 'Pegnitz'),(2, 'Emma', 'Finkenweg 1', '91257', 'Pegnitz'),(3, 'Jutta', 'Einsteinstraße 5', '91284', 'Neuhaus an der Pegnitz'),(4, 'Ronja', 'Albertstraße 11', '91284', 'Neuhaus an der Pegnitz'),(5, 'Vanessa', 'Anne-Frank-Straße 55', '91257', 'Pegnitz'),(6, 'Emma', 'Marktplatz 5', '91248', 'Neuhaus');CREATE TABLE `position` (  `PositionNr` int(11) NOT NULL,  `RechnungNr` int(11) NOT NULL,  `ArtikelNr` int(5) NOT NULL,  `Menge` int(5) NOT NULL DEFAULT 1) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `position` (`PositionNr`, `RechnungNr`, `ArtikelNr`, `Menge`) VALUES(1, 1, 1, 5),(2, 1, 2, 10),(3, 2, 3, 4),(4, 2, 4, 2),(5, 3, 4, 100),(6, 3, 3, 50),(7, 4, 1, 10),(8, 5, 2, 5),(9, 6, 1, 1),(10, 6, 2, 10),(11, 6, 3, 50),(12, 6, 4, 20);CREATE TABLE `rechnung` (  `RechnungNr` int(11) NOT NULL,  `RechnungsDatum` date NOT NULL,  `LieferDatum` date DEFAULT NULL,  `Kopftext` varchar(255) DEFAULT NULL,  `KundeNr` int(11) NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;INSERT INTO `rechnung` (`RechnungNr`, `RechnungsDatum`, `LieferDatum`, `Kopftext`, `KundeNr`) VALUES(1, '2024-07-01', '2024-07-03', 'Vereinbarungsgemäß stellen wir in Rechnung:', 1),(2, '2024-06-26', '2024-07-01', 'Vereinbarungsgemäß stellen wir in Rechnung:', 2),(3, '2024-07-02', '2024-07-03', 'Vereinbarungsgemäß stellen wir in Rechnung:', 3),(4, '2024-07-02', '2024-07-04', 'Vereinbarungsgemäß stellen wir in Rechnung:', 1),(5, '2024-06-25', '2024-07-01', 'Vereinbarungsgemäß stellen wir in Rechnung:', 2),(6, '2024-06-12', '2024-06-26', 'Vereinbarungsgemäß stellen wir in Rechnung:', 5);ALTER TABLE `artikel`  ADD PRIMARY KEY (`ArtikelNr`);ALTER TABLE `kunde`  ADD PRIMARY KEY (`KundeNr`);ALTER TABLE `position`  ADD PRIMARY KEY (`PositionNr`);ALTER TABLE `rechnung`  ADD PRIMARY KEY (`RechnungNr`);ALTER TABLE `artikel`  MODIFY `ArtikelNr` int(5) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;ALTER TABLE `kunde`  MODIFY `KundeNr` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;ALTER TABLE `position`  MODIFY `PositionNr` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=13;ALTER TABLE `rechnung`  MODIFY `RechnungNr` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;COMMIT;





