## Einführung

Um Variablen im Text einzufügen, werden Handlebars-Ausdrücke verwendet. Diese werden hier Schritt für Schritt eingeführt. Ein Beispiel für einen einfachen Ausdruck: 

```handlebars
{{ model.zeiten.zeit_beginn_tag }}
```

Allgemein: 

```handlebars
{{ <Pfad zur Variable> }}
```

Diese Handlebars können dann überall im Text verwendet werden, um dynamischen Text einzufügen.

## Pfad zur Variable

In `public/assets/manual/manual.yaml` finden sich alle Variablen der Einstellungen im Regelwerk. Diese können im Text dynamisch verwendet werden. Nehmen wir als Beispiel die `Spielgruppen`-Sektion:

```yaml
spielgruppen:
  dorfgemeinde:
    nachtaktiv: true
  werwolf_gruppe: true
  jaeger_gruppe:
    aktiv: false
    tagaktiv: true
    siegesbedingung: false
```

Für der Variable `nachtaktiv` entsteht der Pfad `model.spielgruppen.dorfgemeinde.nachtaktiv`. Jede Einrückng wird im Pfad mit einem `.` getrennt. 
Alle Variablen, die der Datei `manual.yaml` definiert sind, sind mit `model.` verwendbar.
Alle Variablen, die der Datei `defaults.yaml` definiert sind, sind mit `defaults.` verwendbar.
Informationen zu Variablen von Rollen sind im eigenen [Wikieintrag](https://github.com/walamana/werwolf-telegram/wiki/Neue-Rollen-erstellen) zu finden.

## Beispiele für Handlebars-Ausdrücke

**Einfaches Einfügen von Variablenwerten:**
```handlebars
{{ model.zeiten.zeit_beginn_tag }}
{{ <Pfad zur Variable> }}
```

**Nur einfügen, wenn Variable ist `true`:**
```handlebars
{{#if model.spielgruppen.dorfgemeinde.nachtaktiv }} Die Dorfgruppe ist aktivert. ...{{/if}}
{{#if <Pfad zur Variable> }} <Text> {{/if}}
```

**Nur einfügen, wenn Variable ist `falsch`:**
```handlebars
{{#unless model.rollen.rollenuebersicht_amount }}*Anzahl unbekannt*{{/unless}}
{{#unless <Pfad zur Variable> }} <Text> {{/unless}}
```

**HTML Text einfügen**
Aus Sicherheitsgründen werden alle Werte der Handlebars als sicherer Text eingefügt. Möchte man HTML Text einfügen (z.B. für Icons) müssen Handlebars-Ausdrücke mit 3 geschweiften Klammern versehen werden:
```handlebars
{{{ defaults.liste_spielleiter }}}
```

**HTML Text einfügen + Handlebars verwenden**
Um HTML Text einzufügen, der wiederum Handlebars enthällt, muss ein Helferparameter verwendet werden:
```handlebars
{{{ handlebars @root defaults.zeiten.list_fourth }}}
{{{ handlebars @root <Pfad zur Variable> }}}
```
Die kann z.B. bei Markdown-Tabellen von Vorteil sein, da in diesen eine Zelle in einer Zeile stehen muss