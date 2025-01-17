## 30.08.2024
Was habe ich gemacht?

Ich habe nach einer Idee gesucht und mache als Webseite eine Eindrucksseite für die Altstadt Winterthur

Wo gabs Probleme?

Wo die Fotos gemacht werden sollten.

Wie geht's weiter?

Wireframe

## -- 06.09.2024
Was habe ich gemacht?

Erstmalige Struktur der Webseite fertig

Wo gabs Probleme?

Die ganten Margins gaben mir Probleme, weil gewisse Blöcke grösser sind als sie sein sollten.

Wie geht's weiter?

Bilder erstelln und Animationen

<img width="826" alt="6September" src="https://github.com/user-attachments/assets/2275bfcc-54a7-463f-83c4-f0b6c599787a">


***
## -- 13.09.2024
Was habe ich gemacht?

Carousel und eine wenig CSS

Wo gabs Probleme?

Das Zentrieren gibt mir Schwierigkeiten

Wie geht's weiter?

Components erstellen und Animationen


***
## -- 27.09.2024
Was habe ich gemacht?

Ich habe an der Animation gearbeitet und die Navbar fertig gestellt

Wo gabs Probleme?

wie ich es noch weiter ausbauen möchte

Wie geht's weiter?

Bilder fertig stellen, wie auch videos

<img width="802" alt="image" src="https://github.com/user-attachments/assets/e4f7f83b-d629-439b-a0ba-49d683d4e4a7">

***
## -- 25.10.2024
Was habe ich gemacht?

Ich habe die Planung erweitert und konkreter beschrieben.
Ich habe die Backlogs erweitert und genauerer beschrieben.

<img width="861" alt="image" src="https://github.com/user-attachments/assets/72c01e7c-26c2-4963-b880-1b76831abb9c">


Wo gabs Probleme?

Zu wissen wie ich weiter vorgehe bei der Programmierung der Webseite.

Wie geht's weiter?

Bilder einfügen und passend strukturieren.

## -- 01.11.2024
Was habe ich gemacht?
Überarbeitung gewisser Dinge

Wo gabs Probleme?
viele Errors, die habe ich aber fixen können.

Wie geht's weiter?
Bilder einfügen und passend strukturieren.


## -- 08.11.2024
Was habe ich gemacht?
Ich habe eine spezielles Rad implementiert, dass die Farbpalette je nach Saison sich ändert.

Wo gabs Probleme?
Die Zentrierung und wie es Funktionieren sollte.

Wie geht's weiter?
Bilder anhand der Saisons ändern.

## -- 15.11.2024
Was habe ich gemacht?
Ich habe den Rad für den Saisonwechsel verbessert und dass es automatisch die richtige Saison wählt.
Habe noch die Codestruktur verbessert.

Wo gabs Probleme?
Layout Fehler usw.

Wie geht's weiter?
Die Bilder anhand dem Saison ändern.

## -- 22.11.2024
Was habe ich gemacht?
Ich habe geschaut welche Backend add-ons ich hinzufüge. 3 Ideen, CMS mit Stapi, Benutzerinteraktion und live Wetter.
Ich habe angefangen mit Stapi und habe jetzt Text und Bild gefetched.

Wo gabs Probleme?
Wie Stapi überhaupt funktioniert und wie ich die Bild Url bekomme. Ich habe es aber gelöst

Wie geht's weiter?
Die restlichen Bilder im Content-Manager hinzufügen und auf der Webseite ausgeben

## -- 29.11.2024
Was habe ich gemacht?
**React-Komponenten entwickelt:** Ich habe an der `Orte`-Komponente in React gearbeitet, die es ermöglicht, eine Liste von Orten basierend auf der Saison zu rendern. Dabei wurde ein API-Aufruf an `http://localhost:1337/api/ortes?populate=*` gemacht, um die Ortsdaten zu erhalten und sie in einer Grid-Darstellung zu zeigen.
  

Wo gabs Probleme?
- **`season` Prop war `undefined`:** Beim Debuggen stellte sich heraus, dass die `season`-Prop in der `Orte`-Komponente anfangs `undefined` war, was dazu führte, dass die Filter-Funktion nicht wie erwartet funktionierte. Es war notwendig, die Prop korrekt zu übergeben und sicherzustellen, dass sie im Komponenten-Aufruf gesetzt wurde.

- **`orte` Array zeigte `[object Object]`:** Beim Versuch, das `orte`-Array zu loggen, erhielt ich nur `[object Object]` anstatt der gewünschten Objektstruktur. Ich habe dies durch die Verwendung von `JSON.stringify()` zur besseren Visualisierung der Objektdaten gelöst.


Wie geht's weiter?
- **Optimierung der API-Antwort:** Ich werde weiterhin die API-Daten im richtigen Format prüfen und sicherstellen, dass die Filter-Funktion auf die richtige Eigenschaft zugreift. Eventuell kann ich die Antwort der API vorher transformieren, falls die Struktur nicht der erwarteten entspricht.

- **Weitere Entwicklung der Ort-Komponente:** Ich werde die `Orte`-Komponente weiter ausbauen, z.B. durch das Hinzufügen von Features wie einem Suchfilter oder einer besseren Darstellung der Orte je nach Saison.

## -- 06.12.2024
Was habe ich gemacht?
- Ich habe an der Integration der Open-Meteo-API in meine React-Anwendung gearbeitet.
- Dabei eine `WeatherCalendar`-Komponente erstellt, die tägliche Wetterdaten (Min-/Max-Temperaturen, Sonnenaufgang/-untergang) und aktuelle Wetterinformationen (z. B. Temperatur) darstellt.
- Eine Hilfsfunktion `fetchWeatherData` mit Axios implementiert, um Wetterdaten von der API abzurufen.
- Layout und Logik für die Anzeige der Wetterdaten in der Kalenderansicht angepasst.

Wo gabs Probleme?
- **Datenstruktur**: Beim Versuch, die aktuellen Wetterdaten anzuzeigen, trat der Fehler *Cannot read properties of undefined (reading 'temperature')* auf. Grund war, dass die API-Daten nicht korrekt verarbeitet wurden.
- **Datenverarbeitung**: Die Rückgabe von `fetchWeatherData` enthielt nur den `daily`-Teil, `current_weather` wurde nicht berücksichtigt.
- **Anzeige-Logik**: Es gab Probleme mit der Darstellung der Wetterdaten für den aktuellen Tag und die nächsten Tage.

Wie geht's weiter?
- Sicherstellen, dass die API-Antwort vollständig verarbeitet wird (inkl. `daily` und `current_weather`).
- Die Datenintegrität vor der Anzeige prüfen, um Fehler bei unvollständigen Daten zu vermeiden.
- Layout und Emoji-Logik weiter verbessern, sodass die Wettercodes dynamisch passende Symbole anzeigen.
- Option zur Aktualisierung der Daten hinzufügen und ggf. weitere Funktionen (z. B. stündliche Vorhersagen) implementieren.

## -- 13.12.2024
Was habe ich gemacht?
- **Wetterdaten-Abfrage und Darstellung:**  
  Ich habe in meiner React-App das Laden von Wetterdaten implementiert. Die Wetterdaten werden über eine API abgerufen, die mit den geografischen Koordinaten von Winterthur (47.5, 8.7167) arbeitet. Die aktuellen Wetterinformationen und eine Temperaturanzeige wurden in die Navbar integriert.

- **Zustand und Hook-Management:**  
  Ich habe `useState` und `useEffect` verwendet, um den Zustand der Wetterdaten (`weatherData`) und die aktuelle Temperatur (`atmTemp`) zu verwalten. Der `useEffect`-Hook wird genutzt, um die Daten zu laden und den Zustand zu aktualisieren.

- **Fehlerbehebung:**  
  Während der Entwicklung trat ein Fehler auf, weil versucht wurde, auf `weatherData` zuzugreifen, bevor es vollständig geladen war, was zu einem "Cannot read properties of null"-Fehler führte. Ich habe das Problem behoben, indem ich sicherstellte, dass `atmTemp` nur gesetzt wird, wenn die Wetterdaten tatsächlich verfügbar sind.

- **Saisonabhängige Anzeige:**  
  Ich habe eine saisonabhängige Farbgestaltung in der App implementiert, die auf der aktuellen Jahreszeit basiert. Über `getCurrentSeason` wird automatisch die Saison bestimmt und die entsprechenden Farben für die Benutzeroberfläche angepasst.

Wo gab es Probleme?
- **Asynchronität und `null`-Zugriff:**  
  Das Hauptproblem war der Zugriff auf `weatherData` und `current_weather`, bevor die Daten vollständig geladen waren. Dadurch trat der Fehler "Cannot read properties of null" auf. Dieser Fehler wurde durch die Verwendung eines zweiten `useEffect`-Hooks gelöst, der sicherstellt, dass die Temperatur nur gesetzt wird, wenn `weatherData` verfügbar ist.

- **Datenladesynchronisation:**  
  Da die Wetterdaten asynchron geladen werden, gab es einen Moment, in dem die Komponente versuchte, auf diese Daten zuzugreifen, bevor sie vollständig geladen waren. Das führte zu einem ungewollten Rendering mit `null`-Werten.

Wie geht's weiter?
- **Fehlerbehebung und Tests:**  
  Ich werde sicherstellen, dass alle asynchronen Daten korrekt behandelt werden, um ähnliche Fehler in anderen Bereichen der Anwendung zu vermeiden. Außerdem werde ich Unit-Tests implementieren, um die Robustheit der App zu gewährleisten.

- **Weiterentwicklung der App:**  
  Ich werde die Wetterdaten visuell weiter ausbauen, indem ich zusätzlich zu den Temperaturen auch andere Wetterinformationen wie Windgeschwindigkeit, Luftfeuchtigkeit oder Wetterbeschreibung anzeige.

- **Optimierung der Benutzeroberfläche:**  
  Ich plane, die saisonale Gestaltung zu verfeinern, um eine noch klarere Unterscheidung zwischen den Jahreszeiten zu erzielen und den Nutzern eine ansprechendere visuelle Erfahrung zu bieten.

- **Implementierung zusätzlicher Features:**  
  Weitere Features, wie eine detaillierte Wettervorhersage für mehrere Tage oder eine geographische Standortbestimmung des Nutzers, sollen in der nächsten Phase hinzugefügt werden.

## -- 20.12.2024

Was habe ich heute gemacht?

Heute hast du an einem **React-Komponenten-Projekt** gearbeitet, das Wetterdaten anzeigt. Die Hauptkomponente `WeatherCalendar` lädt Wetterdaten für Winterthur und stellt diese in einem Kalender dar, wobei für jedes Datum das Wetter, die Temperaturen und ein passendes Wetter-Icon angezeigt werden. Du hast auch eine saisonale Farbgebung für den Hintergrund implementiert, die je nach Saison angepasst wird. Zudem hast du mit CSS gearbeitet, um das Design ansprechend zu gestalten.

- **React-Komponenten**: Du hast die `WeatherCalendar`-Komponente erstellt, die mit der API `fetchWeatherData` kommuniziert, um Wetterdaten zu erhalten und anzuzeigen.
- **Datenanzeige**: Die Wetterdaten beinhalten Temperaturen und WMO-Codes für das Wetter, die genutzt werden, um das Wetterbild für jeden Tag anzuzeigen.
- **Saisonale Anpassung**: Das Hintergrunddesign wurde so implementiert, dass es sich saisonal anpasst, abhängig davon, ob Frühling, Sommer, Herbst oder Winter gewählt wird.
- **CSS Design**: Du hast CSS verwendet, um eine ansprechende Wetteranzeige zu erstellen, einschließlich eines modernen Temperaturbalkens und schöner Hover-Effekte.

Wo gab es Probleme?

Es gab keine expliziten Probleme im Verlauf des Codes. Ein potenzielles Problem könnte jedoch in der **Asynchronität** der API-Abfrage liegen, wenn die Daten nicht rechtzeitig geladen werden oder die API Fehler zurückgibt. Auch die Handhabung der unterschiedlichen Wettercodes und deren Darstellung könnte in weiteren Anpassungen noch verbessert werden, um genauere Icons je nach Wetterlage zu liefern.

Ein weiteres mögliches Problem könnte die **Design-Optimierung** sein, wenn es auf verschiedenen Bildschirmgrößen oder Geräten angezeigt wird. Du hast die Grid-Layouts und Bildgrößen berücksichtigt, jedoch könnte es notwendig sein, das Layout noch weiter anzupassen.

Wie geht’s weiter?

- **Optimierung der API**: Du könntest sicherstellen, dass alle notwendigen Fehlerbehandlungen in der API-Abfrage enthalten sind, falls keine Daten zurückgegeben werden.
- **Interaktive Elemente**: Du könntest interaktive Funktionen wie die Auswahl von verschiedenen Orten oder detailliertere Wetterprognosen hinzufügen.
- **Design-Feinschliff**: Weitere Feinabstimmungen des Designs, insbesondere für kleinere Bildschirme (Mobile-Responsiveness), könnten sinnvoll sein.
- **Verfeinerung der saisonalen Anpassungen**: Weitere saisonale oder dynamische Anpassungen für das UI könnten umgesetzt werden, z. B. die Animation von Wettericons oder spezifische saisonale Features (z. B. Schnee im Winter, Regen im Frühling).

Das Projekt scheint auf einem guten Weg zu sein, und die nächsten Schritte wären, die Funktionen zu verfeinern und das UI weiter zu optimieren.

## -10.01.2025

Was habe ich gemacht?

Ich habe das Layout für die Karte und den Wetterkalender so angepasst, dass sie auf größeren Bildschirmen nebeneinander angezeigt werden und auf kleineren Bildschirmen (z.B. auf Mobilgeräten) der Kalender unter die Karte verschoben wird. Dafür habe ich Flexbox verwendet, um die beiden Elemente in einem flexiblen Container zu platzieren. Zudem wurde eine Medienabfrage (`@media`) hinzugefügt, um die Anordnung bei Bildschirmgrößen unter 768px zu ändern.

Wichtige Änderungen:
1. **Flexbox-Layout** für die Karte und den Kalender:
   - Beide Elemente werden nebeneinander angezeigt (`flex-direction: row`).
   - `flex-wrap: wrap` sorgt dafür, dass bei kleineren Bildschirmen die Elemente umgebrochen werden können.

2. **Responsive Design**:
   - Bei einer Bildschirmbreite von weniger als 768px wird die Anordnung von nebeneinander (`row`) auf untereinander (`column`) umgestellt.
   - Beide Elemente werden mit `align-items: center` zentriert, um das Layout auf mobilen Geräten ansprechend zu gestalten.

Wo gab's Probleme?

1. **Flexbox-Konfiguration**: Beim Erstellen des Layouts musste darauf geachtet werden, dass beide Elemente (Karte und Kalender) bei größeren Bildschirmen nebeneinander, aber bei kleineren Bildschirmen untereinander dargestellt werden. Dies erfordert eine korrekte Konfiguration von `flex` und `flex-wrap`.
   
2. **Zentrierung auf mobilen Geräten**: Die Herausforderung war es, beide Elemente sowohl nebeneinander als auch zentriert darzustellen, wenn der Bildschirm auf kleiner umschaltet. Eine präzise Medienabfrage musste geschrieben werden, um diese Umstellung korrekt durchzuführen.

3. **Verwendung von `max-width` und `min-width`**: Es gab die Notwendigkeit, für beide Elemente `min-width` und `max-width` festzulegen, um sicherzustellen, dass die Karte und der Kalender auf verschiedenen Bildschirmgrößen gut dargestellt werden.

Wie geht's weiter?

1. **Testen auf verschiedenen Bildschirmgrößen**: Es sollte auf verschiedenen Geräten getestet werden, um sicherzustellen, dass das Layout sowohl auf großen als auch auf kleinen Bildschirmen funktioniert. Besonders wichtig sind dabei Tablets und Smartphones.

2. **Anpassung der Abstände**: Die Abstände zwischen Karte und Kalender müssen möglicherweise noch weiter angepasst werden, um das visuelle Gleichgewicht zu verbessern, insbesondere auf kleineren Bildschirmen.

3. **Fehlerbehebung und Feinabstimmung**: Falls es in bestimmten Bildschirmgrößen noch Darstellungsprobleme gibt, müssen eventuell noch kleinere Anpassungen in den CSS-Stilen vorgenommen werden. Zum Beispiel könnte das Verhalten bei sehr kleinen Bildschirmen optimiert werden.

4. **Weitere Designverbesserungen**: Es könnte hilfreich sein, zusätzliche Animationen oder Übergänge hinzuzufügen, um das Design noch interaktiver und ansprechender zu gestalten.

Nächste Schritte:
- Testen des Layouts auf realen Geräten (z.B. Smartphones und Tablets).
- Feinjustierung der Flexbox-Eigenschaften.
- Implementierung von visuellen Verbesserungen und Animationen, um das Benutzererlebnis zu optimieren.

## -- 17.01.2025
Was habe ich gemacht?
- Eine React-Komponente `Events` erstellt, die Event-Daten von einer API (`http://localhost:1337/api/events`) lädt und in Form von Karten darstellt.  
- Das Design der Karten wurde in CSS angepasst, inklusive Hover-Effekte und responsiver Darstellung.  
- Eine Karten-Flip-Animation implementiert, die bei Klick auf eine Karte die Rückseite mit der Beschreibung anzeigt.  
- Die Animation wurde mit CSS (`transform: rotateY`) und dem State-Management von React umgesetzt.  
- Die Karten sind flexibel und passen sich der Anzahl der Events sowie der Größe des Bildschirms an.  

Wo gabs Probleme?
1. **Event-Daten laden**:  
   - Anfangs war der Zugriff auf die verschachtelten API-Daten (`response.data.data`) fehlerhaft.  
   - **Lösung**: Die Struktur der API-Daten wurde mit `console.log` analysiert, und die richtige Zugriffsmethode implementiert.  

2. **Flip-Animation**:  
   - Probleme mit der Synchronisierung zwischen CSS-Animation und React-States.  
   - **Lösung**: Zusätzliche Klasse (`is-flipped`) verwendet, die per State gesetzt wird, um den Flip zu steuern.  

3. **Bilder laden**:  
   - Bilder wurden nicht angezeigt, weil die URL falsch zusammengesetzt war.  
   - **Lösung**: Die URL wurde mit `http://localhost:1337${event.picture.url}` dynamisch angepasst.  

Wie geht's weiter?
- **Filter hinzufügen**: Events nach Datum, Kategorie oder Ort filtern.  
- **Responsivität verbessern**: Darstellung auf kleineren Bildschirmen optimieren.  



## --
Was habe ich gemacht?

Wo gabs Probleme?

Wie geht's weiter?

