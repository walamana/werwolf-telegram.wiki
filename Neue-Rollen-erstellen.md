# Neue Rollen erstellen



Alle Rollen befinden sich im Hauptverzeichnis unter `public/assets/manual/roles.yaml`

## Eine einfache Rolle erstellen

Hier ist ein Beispiel für eine einfache Rolle, den Werwölfen:

```yaml
# Der Name der Rolle
Die Werwölfe:
  # Wird für jede Rolle benötigt und ist standardmäßig "1"
  amount: 1
  # Gibt die Bewertung der Rolle an, ob sie den Dorfbewohnern helfen (>0) oder ihnen schaden (<0)
  score: -6
  # Der Erklärungstext. Hier können Variablen verwendet werden.
  template: suchen zusammen mit den anderen Werwölfen jede Nacht ein Opfer aus.
  # Die Gesinnung der Rolle. Aktuell gehört sie der Gesinnung "evil", also der dunklen Gesinnung an.
  attitude: evil
  # Dateiname des Symbols.
  icon: werwolf
```

Die neue Rolle muss dann am Ende der Rollendatei angefügt werden.

Allgemein gilt:

```yaml
MyRole:
  amount: 1
  score: <number>
  template: <text>
  attitude: <evil | good | unknown>
  icon: <text>  
```

Einige Rollen haben längere Erklärungstexte. Damit die Datei besser lesbar bleibt, kann der Text in eine neue Zeile gerückt werden. Dafür muss hinter dem `template:` ein `>-` gesetzt werden. Wichtig ist dennoch, dass der Text weiterhin eingerückt ist!

```yaml
Der Jäger:
  amount: 1
  score: 3
  template: >-
    hat die Möglichkeit kurz vor seinem Tod mit seinem letzten Schuss eine
    weitere Person mit in den Tod nehmen. Durch seinen Tod verwandelt sich sein
    Hund zum Werwolf. Da der Jäger seinen treuen Hund über alles liebt, kann er
    nicht erschießen! ...
  attitude: good
  icon: jaeger
```
 

## Variablen in Erklärungstexten

### Globale Variablen

Globale Variablen aus den aktuellen Einstellungen (z.B. Uhrzeiten) können auch im Erklärungstext verwendet werden. Hierfür kann ein Handlebars-Ausdruck verwendet werden, der im Templatetext eingefügt wird. Um zum Beispiel die Uhrzeit für das Ende der Nacht einzufügen verwendet man:

```handlebars
{{root.model.zeiten.zeit_ende_rollen_nacht2}}
```

Im Gegensatz zur Regelwerkvorlage muss hier vor jeder Variable auf `root` verwiesen werden, um zurück in den globalen Kontext zu gelangen. 

### Lokale Variablen

Manchmal kann es von Vorteil sein, einen Wert der Rolle im Text zu verwenden. Über `local` können alle Werte der Rolle verwendet werden.

```handlebars
{{local.amount}} // Verweist auf den "amount"-Wert der Rolle 
```

### Eigene Variablen

Einige Rollen können auf verschiedene Weise gespielt werden. Der Spielleiter kann zum Beispiel entscheiden, ob die Hexe das Opfer der Nacht erfährt, oder eben nicht. Um diese Möglichkeit zu bieten, können Variablen eingeführt werden. Hier als Beispiel:

```yaml
Die Hexe:
  amount: 1
  score: 4
  template: >-
    erwacht jede Nacht um 00:00 Uhr nach den Werwölfen. Sie hat einen Heiltrank,
    mit der sie ...
  attitude: good
  icon: hexe
  # Hier wird ein neuer Eintrag "other" eingeführt
  other:
    # Das ist der Name, der später als Variable verwendet werden kann
    erfaehrt_namen:
      # Der Name wird in den Einstellungen neben den Kontrollwerkzeugen angezeigt
      name: Erfährt Namen der Opfer
      # Gibt den Typen der Variable an, hier eine an/aus Variable
      type: toggle
      # Standardwert, hier "true", also "an"
      value: true
```

Diese Variable kann jetzt verwendet werden, um im Erklärungstext Elemente zu aktivieren bzw. zu deaktivieren. Hierfür wird ein Handlebars-Ausdurck verwendet. Hier wird also der Teil `**nicht**` nur eingefügt, wenn `erfaehrt_namen` den Wert `false` ist. Um auf die lokalen Variablen zugreifen zu können, muss im Handlebars zuerst mit `local` auf die lokalen Variablen verwiesen werden. 

```yaml
Die Hexe:
  template: >- erwacht jede Nacht um 00:00 Uhr nach den Werwölfen. Sie hat einen Heiltrank,
    mit der sie das bzw. eines der Opfer der Werwölfe retten kann, und einen
    Todestrank, mit der sie eine Person aus dem Dorf vergiften kann. Die erfährt
    dabei die Namen der Opfer{{#unless local.other.erfaehrt_namen.value}}
    **nicht**{{/unless}}.
```

Folgende Typen sind möglich:

- `toggle`:

```yaml 
erfaehrt_namen:
  name: Erfährt Namen der Opfer
  type: toggle
  value: true
```

- `number`:

```yaml 
extrastimme:
  name: Extra Stimmen
  type: number
  value: 1
```

- `time`:

```yaml 
ergebnis_zeit:
  name: Uhrzeit Ergebnis
  type: time
  value: 16:30
```

- `option`:

```yaml 
erkenntnis:
  name: Erkenntnis über den Spieler
  type: option
  value: Gesinnung
  options:
    - Gesinnung
    - Rolle
```
