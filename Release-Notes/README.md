# Release Notes | E-Rechnung
  
> [!TIP]
> Die Anleitung für das Update finden Sie [hier](https://e-rechnung.cobra-hilfe.de/docs/Update)

Download: [Installer](https://github.com/cobra-computer-s-brainware-AG/E-Rechnung/releases)

## 2.0.1.41
* ### NEU: Prüfung der innergemeinschaftlichen Lieferung
  Bei der innergemeinschaftlichen Lieferung werden neu das Lieferland und die USt-IdNr. des Käufers geprüft.

* ### Bugfixes und Diverse
  Die Steuerart `O`, Storno, Export und die Prüfung von Format und Platzhaltern wurden verbessert.

  Die Einstellungen, der Viewer und diverse Meldungen wurden überarbeitet.

## 2.0.1.4
* ### NEU: Platzhalter `{Rechnungstyp}`
  Der neue Systemplatzhalter gibt `Rechnung`, `Storno` oder `Gutschrift` aus und kann in der Vorlage und im Kontakteintrag verwendet werden.

* ### Bugfixes und Diverse
  Die Einstellungen werden schneller geladen und gespeichert.

  Die Platzhalter im Kontakteintrag werden vor der Erstellung geprüft.

  Die Berechnung und Ausgabe der Umsatzsteuer, von Storno und Gutschrift sowie von Zu- und Abschlägen wurde korrigiert.

  Der Viewer, das Client-Setup und diverse Meldungen wurden verbessert.

## 2.0.1.3
* ### NEU: Zahlungsart per Filter
  Bei `SEPA-Lastschrift` kann neu ein Filter gesetzt werden. Passende Rechnungen werden per SEPA-Lastschrift erstellt, alle anderen als Überweisung. #CH-205

* ### NEU: Platzhalter `{Anzahlung}` und `{Zahlbetrag}`
  Neue Platzhalter für die Word-Vorlage. Der QR-Code verwendet neu den Zahlbetrag. #CH-207

* ### Bugfixes und Diverse
  Beim Storno wird die Anzahlung neu korrekt abgezogen. Bei Gutschrift, Storno oder Zahlbetrag 0 wird kein QR-Code mehr ausgegeben. #CH-207

  Die Felder im `Kontakteintrag` werden neu fest angezeigt und sind durchsuchbar.

## 2.0.1.2
* ### NEU: Stornierte Rechnungen erkennbar
  Nach einem Storno erhält die Originalrechnung neu den Rechnungstyp `Rechnung/Storno`. Bestehende Rechnungen mit Storno werden beim Update automatisch angepasst. #CH-202

* ### Bugfixes und Diverse
  Ein Storno erhält neu das aktuelle Datum als Rechnungsdatum. #CH-201

  Der Absturz beim Storno, wenn keine `Rechnungsnummer` zugeordnet ist, wurde behoben. #CH-204

## 2.0.1.1
* ### NEU: Einzelrechnung mit Verweis auf eine vorherige Rechnung
  Sind die Felder `Ref. auf vorh. Rechnung` oder `Datum vorh. Rechnung` befüllt, kann bei der Einzelrechnung neu zwischen `Rechnung` und `Gutschrift` gewählt werden, z. B. für eine Schluss- oder Korrekturrechnung. In diesem Fall ist kein Rechnungstyp vorausgewählt.

* ### Bugfixes und Diverse
  Der Fehler beim Erstellen eines Stornos, wenn in den Einstellungen keine `Bemerkung` konfiguriert ist, wurde behoben. Für den Rechnungstyp `Storno` ist die `Bemerkung` in den Einstellungen unter `Rechnung` neu ein Pflichtfeld. Der Storno-Text wird zudem vor die bestehende Bemerkung der Rechnung gesetzt, statt diese zu ersetzen. Das Exportdatum der ursprünglichen Rechnung wird nicht mehr übernommen.
  
## 2.0.1.0
* ### NEU: Platzhalter für Zahlungsdaten und Verkäufer
  In den Einstellungen unter `Zahlungsdaten` und `Verkäufer` kann neu auch ein Platzhalter angegeben werden, z. B. `{IBAN1}` oder `{Superid.IBAN2}`. Der Wert wird bei der Erstellung aus dem Datensatz übernommen. #CH-148
  > Die genauen Feldnamen entnehmen Sie der Datenbankstruktur oder erfragen sie bei Ihrem cobra-Systemadministrator.

* ### NEU: Prüfung von IBAN und BIC
  IBAN und BIC werden neu auf Format und Prüfziffer validiert.

* ### NEU: Automatische Update-Suche
  Die Update-Einstellung wird neu zentral gespeichert. Wer die Suche abgelehnt hat, wird erst nach einem Versionswechsel oder nach 90 Tagen ohne Update-Suche erneut gefragt.

* ### Bugfixes und Diverse
  Der Absturz von cobra beim Öffnen der Einstellungen, wenn die Rechnungstabelle eines Formats nicht vorhanden ist, wurde behoben. #CH-189

  Der Fehler bei der Einzelrechnung, wenn ein Datensatz nicht den Filterkriterien entspricht, wurde behoben. #CH-188

  Die Anzeige der Fehleranzahl (Badges) in den Einstellungen wurde überarbeitet.

  Die Stabilität der Einstellungen wurde verbessert.

## 2.0.0.33

* ### NEU: Platzhalter in Textfeldern
  Platzhalter können neu auch in Textfeldern der Vorlage verwendet werden.

* ### NEU: Filter für Positionen sowie Zu- und Abschläge
  In den Einstellungen kann unter `Position` und `Zu- und Abschlag` neu ein freier Filter konfiguriert werden. [#CH-149](https://www.cobrapartner.eu/Forum/Partnerforum76/filter-rechnungspositionen_topic26399.html)

* ### Bugfixes und Diverse
  Die Beschreibungen in den Einstellungen sowie die Hinweis- und Fehlermeldungen wurden überarbeitet.  

  Der Fehler bei einem ungültigen Ländercode wurde behoben.

  Der Anzeigefehler in der Filterliste wurde behoben. Zudem werden die Spalten alphabetisch sortiert. 

## 2.0.0.29

* ### Bugfixes und Diverse
  Der fehlende Ausnahmegrund bei abweichendem Steuercode wurde ergänzt. [#CH-147](https://www.cobrapartner.eu/Forum/Partnerforum76/fehlender-ausnahmegrund-bei-steuercode-e_topic26396.html)

## 2.0.0.28

* ### Bugfixes und Diverse
  Die Anzeige der Felder beim Tabellenwechsel in den Einstellungen wurde stabilisiert. #CH-181

  Die [Online-Hilfe](https://e-rechnung.cobra-hilfe.de) wurde angepasst.

## 2.0.0.27

* ### NEU: Adresszusatz  
  In den Einstellungen unter `Verkäufer` und `Käufer` kann eine zusätzliche Adresszeile eingegeben werden, die verwendet werden kann, um weitere Einzelheiten in Ergänzung zur Hauptzeile anzugeben. [#CH-101](https://www.cobrapartner.eu/Forum/Partnerforum76/topic26391.html)

* ### Bugfixes und Diverse

## 2.0.0.25
* ### Bugfixes und Diverse
  Der Fehler, dass das Lieferdatum nicht mehr ausgegeben wird, wenn ein Zeitraum angegeben war, wurde behoben. Zusätzlich sind nun auch Mischdatensätze möglich.

## 2.0.0.24
* ### Bugfixes und Diverse
  Wird ein Abrechnungszeitraum angegeben, kann neu optional ein Liefer-/Leistungsdatum angegeben werden. [#CH-67](https://www.cobrapartner.eu/Forum/Partnerforum76/topic26386.html)

  Die Installer entsprechen neu den aktuellen Sicherheitsstandards.

## 2.0.0.22
* ### Bugfixes und Diverse
  Der Fehler im Viewer, wenn keine Zahlungsbedingung vorhanden ist, wurde behoben.
  
  Der Rundungsfehler bei der Umsatzsteuer wurde behoben. 

  Der Fehler beim Wechsel der Tabellen in den Einstellungen wurde behoben.

  Die Online-Hilfe wurde angepasst. 

## 2.0.0.18 Beta 

* ### NEU: E-Rechnung-Dateiexport  
  Neu können in `cobra One GROW` und `cobra One MAX` Rechnungen exportiert werden.

* ### NEU: Erweiterte Filterfunktion
  In den Einstellungen unter `Filter` stehen neu erweiterte Filterfunktionen zur Verfügung. 

* ### Bugfixes und Diverse
  Das fehlende Sprachpaket wurde im `ClientSetup.64.V2` ergänzt.

  Der Warenwert wurde in der Word-Vorlage ergänzt. [#163](https://www.cobrapartner.eu/Forum/Partnerforum76/netto-mit-zu-und-abschlgen-wird-falsch-berechnet_topic26346.html)

  Der Beschreibungstext für die Handelsregisternummer wurde korrigiert. [#158](https://www.cobrapartner.eu/Forum/Partnerforum76/erechnung-validierungsprobleme_topic26306.html)

  Die Handelsregisternummer für den Käufer wurde ergänzt. [#159](https://www.cobrapartner.eu/Forum/Partnerforum76/erechnung-validierungsprobleme_topic26306.html)

  Vor der Erstellung der Datenbankstruktur wird nun die Anzahl der Tabellen geprüft. [#146](https://www.cobrapartner.eu/Forum/Partnerforum76/anzahl-additionals-bei-installation-erechnungen_topic26223.html)


## 2.0.0.16 Beta 

* ### NEU: Handelsregisternummer  
  In den Einstellungen unter `Verkäufer` kann die Handelsregisternummer konfiguriert werden.

 

## 2.0.0.15 Beta 

* ### Bugfixes und Diverse
  Der Fehler bei Gutschriften wurde korrigiert. [#160](https://www.cobrapartner.eu/Forum/Partnerforum76/gutschriften-und-mahnwesen-geplant_topic26190.html)

  Die Version 1.1.4.2 wurde zusammengeführt. 
  

## 2.0.0.14 Beta 

* ### Bugfixes und Diverse
  Der Viewer ist jetzt mit 2025 R4 kompatibel.

  Storno und Gutschriften werden jetzt negativ mit Systemplatzhalter angezeigt.
  
  Der CAMT.053-Import wurde zurückgestellt.

  Vor der ersten Generierung wird neu abgefragt, ob eine Steuerpflicht besteht, um den USt.-Satz in Prozent zu konfigurieren.

  Der Standard-Kontakteintrag wurde um den Rechnungstyp erweitert. 

## 2.0.0.11 Beta

* ### NEU: Kennung des Käufers und Buchungsreferenz
  In den Einstellungen unter `Käufer` und `Position` kann neu die Kennung des Käufers und die Buchungsreferenz konfiguriert werden.

* ### Bugfixes und Diverse  
  Im PDF wurden die PDF-XMP-Metadaten ergänzt. [`#156`](https://www.cobrapartner.eu/Forum/Partnerforum76/erechnung-validierungsprobleme_topic26306.html)



## 1.1.4.2

* ### NEU: Kennung des Käufers und Buchungsreferenz
  In den Einstellungen unter `Käufer` und `Position` kann neu die Kennung des Käufers und die Buchungsreferenz konfiguriert werden.

* ### Bugfixes und Diverse  
  Im PDF wurden die PDF-XMP-Metadaten ergänzt. [`#156`](https://www.cobrapartner.eu/Forum/Partnerforum76/erechnung-validierungsprobleme_topic26306.html)

## 1.1.4.1

* ### NEU: Die E-Rechnung-Erweiterung ist auch mit `cobra Classic 2026 R1` kompatibel.
  In der Version 2026 erhalten die Icons im Menüband einen neuen Look.

  
## 1.1.4.0

* ### NEU: Die E-Rechnung-Erweiterung ist auch mit `cobra 2025 R4` kompatibel.
  Bitte führen Sie auf jeder Arbeitsstation das Update `E-Rechnung.ClientSetup.64.V2.msi` aus, um den Client zu aktualisieren. [`#150`](https://www.cobrapartner.eu/Forum/Partnerforum76/_topic26263.html)

* ### Bugfixes und Diverse
  Die Benutzereinstellungen für den ZIP-Export werden jetzt gespeichert. [`#141`](https://www.cobrapartner.eu/Forum/Partnerforum76/_topic26142.html)
 
  Der Update-Fehler mit dem Filter `Letzte Serienrechnung` wurde korrigiert. [`#147`](https://www.cobrapartner.eu/Forum/Partnerforum76/_topic26141.html)
  
  Der fehlende Systemplatzhalter `Kontoinhaber` wurde ergänzt. [`#148`](https://www.cobrapartner.eu/Forum/Partnerforum76/_topic26251.html)
  
## 1.1.3.87

* ### NEU: cobra-Bilder  
  Mit dem Suffix `IMAGE#` können cobra-Bilder in die Hauptvorlage eingebunden werden.  
  Optional lässt sich die Bildgrösse nach dem Hashtag in Zentimetern angeben, z. B. `{E-Rechnung.IMAGE#15x10,5}` oder `{E-Rechnung.IMAGE#}`. `#142`  

## 1.1.3.86

* ### NEU: Handelsregisternummer  
  In den Einstellungen unter `Käufer` kann nun die Handelsregisternummer konfiguriert werden.

* ### Bugfixes und Diverse
  Bereits verwendete Felder werden in den Einstellungen nicht mehr angezeigt.
 
## 1.1.3.85

* ### Bugfixes und Diverse
  Letzte Benutzereingaben für den ZIP-Export werden jetzt gespeichert.
 
## 1.1.3.82

* ### Bugfixes und Diverse
  Der Kommafehler bei der Position wurde korrigiert.

## 1.1.3.81

* ### NEU: ButtonCommand 2025.2
  Es gibt einen neuen ButtonCommand für Version 2025.2.

* ### Bugfixes und Diverse
  Der Fehler beim ZIP-Export wurde korrigiert.

## 1.1.3.80

* ### NEU: E-Rechnung ZIP-Export
  Neu können die E-Rechnungen als ZIP exportiert werden, um sie als Bündel Ihrem Steuerberater zu übergeben. `#129`    
  [ZIP-Export](https://e-rechnung.cobra-hilfe.de/docs/Zip)

* ### Bugfixes und Diverse
  Die Unterstützung der cobra-Version `2023` wurde für die E-Rechnung-Erweiterung eingestellt.

  Der Anzeigefehler der Mengenanzeige im XViewer wurde behoben. `#133`

## 1.1.3.7

* ### NEU: Alphabetische Anzeige der Formate
  Neu werden die Formate in alphabetischer Reihenfolge angezeigt. 

* ### Bugfixes und Diverse
  Der Fehler bei der MwSt.-Berechnung bei Abschlägen wurde korrigiert. `#127`

  Der Fehler beim Ablegen von Dokumenten in Drittanbieter-DMS wurde korrigiert. `#131`

  Die Installer für die E-Rechnung wurden signiert. 
  
## 1.1.3.6

* ### NEU: Direkter Zugriff auf XRechnung aus Kontakteintrag
  Neu kann der Viewer die XRechnung direkt aus einem Kontakteintrag öffnen. Zudem lässt sich die eingebettete XRechnung einer E-Rechnung direkt aus dem PDF visualisieren. `#99`
  
* ### NEU: cobra-Benutzerattribute
  Neu können die cobra-Benutzerattribute als Platzhalter in Word-Vorlagen verwendet werden. `#123`   
  [Benutzerattribute](https://e-rechnung.cobra-hilfe.de/docs/VorlagePlatzhalter#benutzerattribute)
 
* ### Bugfixes und Diverse

  Die Fehlermeldung bei zu kurzer E-Mail für den Versand wurde überarbeitet. [`#124`](https://www.cobrapartner.eu/Forum/Partnerforum76/prfung-feldlnge-emailadressen_topic26082.html)

  Die Gläubiger-IBAN wurde in Schuldner-IBAN umbenannt, und der Gläubiger-BIC wurde entfernt.  
  Für die Mandatsreferenz stehen neu die Felder der Adress- und der E-Rechnung-Tabelle zur Verfügung.  
  Der Fehler im Giro-QR-Code bei Lastschrift wurde behoben. [`#125`](https://www.cobrapartner.eu/Forum/Partnerforum76/feldauswahl-sepalastschrift_topic26086.html) 

  

## 1.1.3.5

* ### Bugfixes und Diverse
  Für `Einzelpreis` steht neu der Typ `Rechenfeld` zur Auswahl. `#112`

  Der Filterfehler bei Einzelrechnung wurde behoben. `#115`
  
  Der Fehler mit öffentlichen Gruppenkontakten wurde behoben. [#116](https://www.cobrapartner.eu/Forum/Partnerforum76/kontakteintrag-nicht-sichtbar_topic26077.html)

  Der Fehler mit der Eingabemaske in der Ansicht wurde behoben. [#118](https://www.cobrapartner.eu/Forum/Partnerforum76/menpunkt-einzelrechnung-verliert-datensatzfokus_topic26071.html)
  
  Im Viewer wurde der ZUGFeRD-Dateiname korrigiert.
  
  Im Viewer wurde ein neuer Disclaimer hinzugefügt. 
  
  Die Darstellung der Angaben zu personenbezogenen Daten wurde korrigiert.
 
  Performance-Optimierungen.

## 1.1.3.4

* ### NEU: E-Mail für Versand Kopierfunktion
  Die Kopierfunktion für E-Mail für Versand lässt sich jetzt konfigurieren.  
  Hierfür steht die Auswahl: `Bestehende Feldinhalte ersetzen` und `Bestehende Feldinhalte nicht ersetzen`. [#111](https://www.cobrapartner.eu/Forum/Partnerforum76/rechnungsemail-nicht-berschreiben_topic26065.html)    
  [E-Mail für Versand Kopierfunktion](/Erste-Schritte/Erweiterte_Einstellungen.md#e-mail-für-versand-kopierfunktion)

* ### Bugfixes und Diverse

  Die Update-Suche wurde überarbeitet.
   
  
## RC 1 Patch 3.3

* ### NEU: Automatisch nach Updates suchen
  Um stets die neuesten Features und Sicherheitsverbesserungen nutzen zu können, werden Sie in den Einstellungen einmalig nach der automatischen Updatesuche gefragt. `#109`

* ### Bugfixes und Diverse

  Bei der Meldung mit dem ISO-3166-1-alpha-2-Länderkürzel wird ein Hyperlink zur cobra-Hilfe angezeigt. `#108`

  Die Update-Meldung wurde verständlicher formuliert. [#106](https://www.cobrapartner.eu/Forum/Partnerforum76/updatemeldung_topic26058.html)
  
## RC 1 Patch 3.2

* ### Bugfixes und Diverse

  Die Platzhalter für `Zu- und Abschlag` können nun auch in der Word-Vorlage verwendet werden. `#96`

  Die verwendete ZUGFeRD-Version ist in den Einstellungen ersichtlich. `#100`
  
  Der Fehler im ZUGFeRD-Dateinamen wurde behoben. `#101`

  Der Fehler beim Feld `Land` mit dem Wert NULL wurde behoben. `#102`

  Beim automatischen Generieren wird der `INSTEAD_OF_DELETE`-Trigger erstellt. Anschliessend muss cobra neu gestartet werden! `#103`

## RC 1 Patch 3.1

* ### NEU: Weitere Kontaktfelder (CRM PRO/BI)
  In den Einstellungen unter `Kontakteintrag` können weitere Kontaktfelder befüllt werden. Dieses Komfort-Feature steht ausschließlich CRM PRO/BI-Kunden zur Verfügung. `#54`     
  [Weitere Kontaktfelder](/Erste-Schritte/Erweiterte_Einstellungen.md#weitere-kontakt-felder)

* ### NEU: Konfigurierbare Steuerart
  In den Einstellungen unter `Position` oder `Zu- und Abschlag` kann die Steuerart einem Steuersatz zugewiesen werden. Nicht zugeordnete Steuersätze werden automatisch der Steuerart (S) zugewiesen. Der Steuersatz 0 wird der Steuerart (Z) zugeordnet. `#92`     
  [Steuerart konfigurieren](/Erste-Schritte/Erweiterte_Einstellungen.md#steuerart-konfigurieren)

* ### NEU: Nach Update suchen
  Neu kann über die Schaltfläche `Update suchen` geprüft werden, ob eine neuere Version verfügbar ist. `#94`     
  [Menüband](/Erste-Schritte/Start.md)

* ### Bugfixes und Diverse

  Im Feld `Bemerkung` wird der Standardtext als Platzhalter angezeigt.

  Im Viewer werden jetzt alle Zahlungsbedingungen angezeigt. `#6`

  Im Viewer wurde das Anzeigeformat für die Anzahl korrigiert. `#89`

  Die Übersicht der Serienrechnung wird nach dem Feld `ID` sortiert. `#90`

  Länderkürzel, die nicht dem ISO-Alpha-2-Format entsprechen, können nicht mehr ausgegeben werden. `#91`

  Das Fälligkeitsdatum ist jetzt ein Pflichtfeld.

## RC 1 Patch 2

* ### NEU: cobra-hilfe.de
  Die komplette Anleitung finden Sie neu unter: https://e-rechnung.cobra-hilfe.de

* ### NEU: Disclaimer
  Der Disclaimer in den Einstellungen wurde überarbeitet, und zusätzlich wurde die Rechtschreibung korrigiert.

* ### NEU: Validierung des cobra-Systemverzeichnisses 
  Der `E-Rechnung.Installer.msi` validiert das cobra-Systemverzeichnis. Zusätzlich wird das E-Rechnung-Verzeichnis nur geöffnet, wenn der Loader noch nicht installiert ist. `#85`

* ### NEU: USt heisst jetzt USt in Prozent
  In den Einstellungen unter `Position` sowie `Zu- und Abschlag` wurde das Feld `USt` in `USt in Prozent` umbenannt. `#83`

* ### Bugfixes und Diverse
  Der Fehler im Zusammenhang mit dem Unterdokument wurde behoben. `#77`

  Die Fehlermeldung für die Validierung der Platzhalter wurde angepasst.
 
  In den Einstellungen unter `Dokument` wurden wieder drei Punkte angezeigt.

  Der Fehler bei SetUserWindowSize wird nicht mehr protokolliert.

  Die Serienrechnung ist in der cobra-Demoversion nicht verfügbar.

  Die E-Rechnung-Erweiterung funktioniert nur mit gültiger AGV.

  Das Feld `E-Mail für Versand` muss die gleiche Länge haben wie das E-Mail-Feld in der Adresstabelle. `#80`

  In den Einstellungen wird der logische Name der Tabelle angezeigt. `#81`

  Die IBAN muss eine Länge von mindestens 15 und maximal 31 Zeichen haben.

  Eingabepflichtige Felder werden in der Datenbankstruktur nicht angezeigt. Die Membership und Membershipext wurden korrigiert. `#79`

  Der Fehler mit leeren Datenbanken bei der Generierung der Demodatensätze wurde behoben. `#84`

  Wird in der `Zu- und Abschlagstabelle` kein Wert im Feld `Grundbetrag` angegeben, wird auch kein Wert ausgegeben. `#82`

  Der Fehler, dass der Filter nicht in den Einstellungen angezeigt wurde, wurde behoben. `#88`
  
## RC 1

* ### NEU: Einstellungen Validierung
  In den Einstellungen werden Validierungen direkt über die neuen Badges angezeigt. `#69`
 
* ### Bugfixes und Diverse

  Vertragsnummer und Projektkennung fehlten in der XRechnung. `#74` 

  Beim Erstellen der Kopierregel kann der Vorgang abgebrochen werden. Falls die Kopierregel nicht erstellt werden kann, wird ein entsprechender Hinweis ausgegeben. `#72`

  Die Tabelle `Zu- und Abschlag` ist jetzt optional. `#71`

  Die E-Rechnung wird bei einem Update in `Programme und Features` aktualisiert. `#68`

## Beta 10

* ### NEU: cobra 2025
  Die E-Rechnung-Erweiterung ist auch mit `cobra 2025` kompatibel.

* ### NEU: Zugriffsbeschränkung für Einstellungen
  Die Einstellungen sind nur zugänglich, wenn der Benutzer über die Berechtigung für die Datenbankstruktur verfügt. `#60`

* ### NEU: Zu- und Abschläge
  Neu können Zu- und Abschläge auf Rechnungsebene hinzugefügt werden, wofür eine untergeordnete Tabelle zur Rechnung ergänzt wird. Für die Zu- und Abschläge stehen zudem neue Platzhalter in der Word-Vorlage zur Verfügung. `#46`     
  [Zu- und Abschläge](/Erste-Schritte/Allgemeines.md#zu--und-abschlag)

* ### NEU: Reverse-Charge
  Neu kann das Reverse-Charge-Verfahren (Umkehr der Steuerschuldnerschaft) sowohl in den `Positionen` als auch bei `Zu- und Abschlägen` angewendet werden. `#45`       
  [Position](/Erste-Schritte/Einstellungen.md#position)
 
* ### NEU: Allgemein heisst jetzt Rechnung
  In den Einstellungen wurde `Allgemein` in `Rechnung` umbenannt.     
  [Rechnung](/Erste-Schritte/Einstellungen.md#Rechnung) 

* ### NEU: E-Mail-Feld auf Rechnung
  Um die Rechnung einfacher an die E-Mail-Adresse des Käufers versenden zu können, wird ein neues E-Mail-Feld in der Rechnungstabelle benötigt.
  Beim Erstellen der Rechnung wird die E-Mail-Adresse des Käufers in dieses Feld kopiert.
  Dadurch wird die Konfiguration im Serien-E-Mailer für die Ziel-E-Mail-Adresse vereinfacht, und der Serien-E-Mail-Versand wird auch mit CRM PLUS kompatibel. `#58`      
  [Rechnung](/Erste-Schritte/Einstellungen.md#Rechnung)

* ### NEU: Käufer/Rechnungsempfänger
  Wenn in den Einstellungen unter `Käufer` ein Rechnungsempfänger konfiguriert ist, wird der Käufer bei der Generierung automatisch in das Feld Rechnungsempfänger kopiert, sofern dieses leer ist.
  Im Serien-E-Mailer kann dann die Route zum Rechnungsempfänger gewählt werden, sodass der Kontakteintrag bei der richtigen Adresse abgelegt wird. `#66`

* ### Bugfixes und Diverse
  
  Die Texte für Nachlässe wurden angepasst. `#59`

  Die Positionen wurden im PDF nicht korrekt sortiert. `#61`

  Das Laden des Datensatzes wurde optimiert. `#63`

  Leistungsdatum und Abrechnungszeitraum werden bei der Eingabe bereinigt, um unnötige Fehlermeldungen beim Speichern zu vermeiden. `#64`

  Ein leerer Abrechnungszeitraum wird bei der Generierung besser validiert. `#65`

  Allen Konfigurationsfeldern wurde ein Info-Button hinzugefügt.

  Die Tabelle für Zu- und Abschläge wird bei der automatischen Generierung mit erstellt.

  In den Einstellungen wurde der Filter angepasst, sodass das Beziehungsfeld nicht mehr angezeigt wird.

  Die Datenbankstruktur wird nach der automatischen Generierung automatisch neu geladen.
  

## Beta 9 

* ### NEU: Hinweistext Einstellungen
  Beim Speichern wird ein entsprechender Hinweistext in den Einstellungen angezeigt. 

* ### NEU: USt-ID oder Steuernummer
  In den Einstellungen unter `Verkäufer` ist es nicht mehr erforderlich, dass beide Werte vorhanden sind. `#52`      
  [Verkäufer](/Erste-Schritte/Einstellungen.md#verkäufer) 

* ### NEU: Einzelrechnung aktueller Datensatz
  Eine Einzelrechnung kann nur noch für den aktuellen Datensatz erstellt werden.    
  [Einzelrechnung](/Erste-Schritte/Einzelrechnung.md)

* ### NEU: Rechnungsstellung SEPA-Lastschrift 
  In den Einstellungen unter `Zahlungsdaten` kann nun die SEPA-Lastschrift konfiguriert werden.
  Bitte beachten Sie, dass die cobra E-Rechnung-Erweiterung keine SEPA-Lastschriftmandate ausführt.
  Die Erweiterung dient ausschließlich der elektronischen Rechnungsstellung und beinhaltet keine Funktionalität für das Einziehen von Zahlungen. `#38`       
  [Zahlungsdaten](/Erste-Schritte/Einstellungen.md#Zahlungsdaten)

* ### NEU: Abrechnungszeitraum
  In den Einstellungen unter `Allgemein` kann nun ein fixes Datum oder ein Zeitraum konfiguriert werden. `#23`

* ### NEU: Sortierung der Positionstabelle
  In den Einstellungen unter `Position` kann die Sortierung der Positionstabelle konfiguriert werden. `#40`

* ### NEU: Hinweis zur Rückdatierung von Rechnungen
  Liegt das Rechnungsdatum nicht in der Zukunft, wird ein entsprechender Hinweis ausgegeben. `#44`
 
* ### Bugfixes und Diverse
  Der fehlerhafte Platzhalter wurde in der Techlify-Positionsvorlage korrigiert.

  Bessere Validierung der Platzhalter. `#41`

  Der Ansprechpartner-Button wurde in den Einstellungen optimiert. `#42`

  Der Datensatz wird vor der Generierung aktualisiert. `#43`

  Der Viewer schließt sich, wenn keine XRechnung ausgewählt wurde. `#47`

  Die Fenstergrösse bei Serienrechnung passt sich nicht mehr automatisch dem Inhalt an. `#50`

  Der Filter `Letzte Serienrechnung` wurde angepasst. `#51`
 
  Die Validierung beim Speichern wurde optimiert. `#53`


  
## Beta 8

* ### NEU: Kontakt anlegen 
  In den Einstellungen unter `Kontakteintrag` kann nun festgelegt werden, ob ein Kontakteintrag erstellt werden soll.   
  [Kontakteintrag](/Erste-Schritte/Einstellungen.md#kontakteintrag)

* ### NEU: Erweiterte Feldauswahl für Position
  Für `Menge` steht neu der Typ `Rechenfeld` und für `Detailbeschreibung` der Typ `Bemerkung` zur Auswahl.

* ### NEU: Lieferdatum Pflichtfeld
  Das Feld Lieferdatum wird zum Pflichtfeld.

* ### NEU: Variable für Verkäufer-Ansprechperson
  In den Einstellungen unter `Verkäufer` kann nun auch die Variable `{CurUserName}` als cobra-Benutzername verwendet werden.   
  [Verkäufer](/Erste-Schritte/Einstellungen.md#verkäufer)

* ### NEU: Weitere Systemplatzhalter
  Neu können die Systemplatzhalter `{Steuernummer}` und `{Ansprechpartner}` in der Word-Vorlage verwendet werden. Somit sind alle Verkäuferfelder als Platzhalter verfügbar.   
  [Platzhalter](/Erste-Schritte/Vorlage+Platzhalter.md#platzhalter)
 
* ### Bugfixes und Diverse
  Beim Erstellen der Kopierregel für die Artikeltabelle kann jetzt auch ein leeres Feld zugewiesen werden.

  FK1 Membership wurde korrigiert, und der Filter auf den aktuellen Datensatz wurde entfernt. 
  
  Verbesserte Fehlermeldung, wenn Platzhalter in der Word-Vorlage nicht gefunden werden.

  Das Fälligkeitsdatum ist jetzt kein Pflichtfeld mehr.

  Das Rechnungsdatum wird vor der Generierung validiert.

  UI-Anpassungen in den Einstellungen beim Speichern.

  Einstellungen werden in Adress Plus ausgeblendet.

  QR-Platzhalter aus Kontakteintrag entfernt.

  Im Kontakteintrag lassen sich nun auch Zeilenumbrüche hinzufügen.

  Die Systemmaske wird als Eingabemaske gespeichert, wenn die Datenbankstruktur automatisch generiert wird.
 
## Beta 7 

* ### NEU: Rechnungsempfänger (abweichender Käufer)
  In den Einstellungen unter `Käufer` kann jetzt ein Rechnungsempfänger (abweichender Käufer) konfiguriert werden.  
  [Käufer](/Erste-Schritte/Einstellungen.md#käufer)

* ### NEU: Artikelstamm und Kopierregel
  Ab CRM PRO kann bei der automatischen Datenbankgenerierung die Positionstabelle über ein Beziehungsfeld mit einer Artikeltabelle (freie Tabelle) verknüpft werden.  
  Optional kann eine einfache Kopierregel erstellt werden.  
  [automatische Generierung](/Erste-Schritte/Einstellungen.md#automatische-generierung)

* ### Kontakteintrag
  Der Kontakteintrag wird sowohl beim Käufer als auch beim Rechnungsempfänger hinterlegt.
 
* ### Rechnungsnummer
  In den Einstellungen unter `Allgemein` kann nun auch ein virtuelles Feld für die Rechnungsnummer ausgewählt werden.
