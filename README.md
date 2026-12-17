# Wifi-radar bewegingsmelder (versie 4)

Een bordje dat beweging in de kamer ziet door het wifi-signaal te meten. Geen camera, geen microfoon.

- **Geen beweging:** groene radar die heen en weer zwaait
- **Beweging:** rood scherm met BEWEGING
- **Kalibreren of geen wifi:** oranje scherm

Werkt met ESPHome en past ook in Home Assistant. Detectie via [ESPectre](https://esphome.io/components/espectre/).

## Wat heb je nodig?

- LILYGO T-Display (de ESP32-versie met 1,14 inch scherm)
- USB-kabel met datadraden (niet alleen laden)
- ESPHome (Home Assistant add-on, of op de pc: `pip install esphome`)
- 2,4 GHz wifi (5 GHz werkt niet met dit bordje)

## Zo zet je het erop

1. Maak in dezelfde map als het YAML-bestand een `secrets.yaml` met:
   ```yaml
   wifi_ssid: "naam van jouw wifi"
   wifi_password: "jouw wachtwoord"
   ```
2. Sluit het bordje aan met USB.
3. Flash het:
   ```
   esphome run aanwezigheidssensor-radar-versie4.yaml
   ```
   De eerste build duurt een paar minuten. Daarna kan flashen ook draadloos.
4. Laat het bordje 30 seconden helemaal stil liggen: het kalibreert zichzelf (oranje scherm). Daarna start de radar.

## Tips

- Zet hem op een vaste plek, ongeveer tussen jou en de router. Verplaatsen betekent opnieuw kalibreren (stroom eraf en erop).
- Blijf stil tijdens het kalibreren, anders is hij minder gevoelig.
- Flash-fout of geen verbinding? Houd de BOOT-knop (IO0) ingedrukt terwijl je op reset drukt en probeer het opnieuw.
- Heeft jouw bordje 4 MB flash? Zet `flash_size` in het bestand op `4MB`.
- Een ander bordje of scherm? Dan kloppen de pinnen en het schermtype niet.

## Let op

Het meldt **beweging, geen echte aanwezigheid**. Wie stil op de bank zit, kan als "leeg" worden gezien. Stel in Home Assistant een uitschakelvertraging in.

Gebruik op eigen risico. Dit is een hobbyproject, getest op een LILYGO T-Display ESP32.
