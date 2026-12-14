# Bild-Prompts für zentrale NPCs und das Schiff

**Modell:** Nano Banana 2.1, 1K für Porträts, 2K für das Schiff.
**Sprache der Prompts:** Englisch, weil Bildmodelle damit besser arbeiten.
**Format:** Porträts 3:4, Schiff 16:9.

## Vorlagen, die wir brauchen

| Bild | Referenz nötig? | Was |
|---|---|---|
| Dr. Zenn Iral | ja | Sternenflotten-Uniform 2401 (Picard S3 / Enterprise-G). Betazoid: schwarze Iris, menschliches Aussehen. |
| Ivena zh'Tarel | ja | Andorianerin: blaue Haut, weiße Haare, Antennen. Zivile Föderations-Kleidung. |
| Yorin Kalem | ja | Bajoraner: Ohrring, braune Haare, zivile Pilotenkleidung. |
| Gral | ja | Orioner: grüne Haut, dunkle Haare. Händlerkleidung. |
| Chara zh'Vot | ja | Andorianerin: wie Ivena, aber in Söldner-Rüstung. |
| Nidas Rhell | optional | Ex-Minenarbeiter, zivile Arbeitskleidung. Betazoid. |
| Klak | ja | Ferengi: große Ohren, faltige Stirn. Referenz: Quark oder Nog. |
| USS Hamilton | ja | Constitution III (Neo-Constitution). Referenz: Enterprise-G oder Titan-A. |

**Bereits vorhanden:** Die zwei Verugament-Bilder unter `bilder/`.

## Prompts

### Dr. Zenn Iral
> Cinematic character portrait of a male Betazoid Starfleet medical officer in his late 30s, 25th-century Star Trek era, black irises, warm tired face, short dark hair, wearing a Starfleet medical uniform in teal with a communicator badge, holding a medical tricorder, soft sickbay lighting behind him, realistic skin texture, shallow depth of field, 3:4 portrait, no text, no logo.

### Ivena zh'Tarel
> Cinematic character portrait of a female Andorian Federation liaison officer in her mid 40s, 25th-century Star Trek era, blue skin, white hair, two antennae, wearing a practical civilian official coat in muted blue and grey with a Federation insignia pin, holding a datapad, colonial administration office background, realistic skin texture, 3:4 portrait, no text, no logo.

### Yorin Kalem
> Cinematic character portrait of a male Bajoran pilot around 40, 25th-century Star Trek era, brown hair, a traditional Bajoran earring, weathered civilian flight jacket over a worn shirt, tired guarded expression, small shuttle cockpit background, realistic skin texture, 3:4 portrait, no text, no logo.

### Gral
> Cinematic character portrait of a male Orion merchant in his 40s, 25th-century Star Trek era, green skin, dark hair, sly confident smile, wearing rich but slightly worn trader clothing with a green chain emblem on the collar, cargo bay background, realistic skin texture, 3:4 portrait, no text, no logo.

### Chara zh'Vot
> Cinematic character portrait of a female Andorian mercenary enforcer, 25th-century Star Trek era, blue skin, white hair, two antennae, wearing dark tactical armor with a green chain patch, holding a compact phaser, raider bridge background with red alert lighting, realistic skin texture, 3:4 portrait, no text, no logo.

### Nidas Rhell
> Cinematic character portrait of a male Betazoid civilian in his late 30s, 25th-century Star Trek era, black irises, melanin-rich skin, gaunt face, sweat on the brow, tired and controlled expression hiding grief, wearing a worn civilian mining-colony jacket and work shirt in muted earth tones, no Starfleet uniform, dim cramped passenger cabin lighting, realistic skin detail, 3:4 portrait, no text, no logo.

### Klak
> Cinematic character portrait of a middle-aged male Ferengi merchant, 25th-century Star Trek era, large lobed ears, deeply wrinkled forehead, shrewd friendly smile that does not reach the eyes, wearing a rich but slightly worn merchant coat with geometric patterns, holding a small locked case, cramped cargo bay background, warm practical lighting, realistic skin texture, 3:4 portrait, no text, no logo.

### USS Hamilton
> Cinematic hero shot of the USS Hamilton, a 25th-century Starfleet Constitution III class starship, sleek Neo-Constitution design with a circular primary hull, a compact secondary hull, angled pylons and two warp nacelles, phaser strips and a torpedo launcher, passing a blue-green nebula with a small orange moon, dramatic rim lighting, realistic Star Trek starship render, 16:9, no text, no logo.

## Hinweise für die Erstellung

- Referenzbilder immer zusätzlich zum Prompt geben, wenn das Modell sie akzeptiert.
- Uniformen und Schiffsformen sind die häufigsten Fehlerquellen.
- Gesichter mehrfach erzeugen und das beste Ergebnis behalten.
- Keine Markennamen oder Logos in den Prompt schreiben, wenn das Modell sie vermeiden soll.
- Das Modell lehnte Prompts mit „Orion“ und mit Waffen/Alarmlicht ab. Beschreibe stattdessen „alien merchant with olive-green skin“ und eine ruhige Szene. So liefen die Bilder durch.
