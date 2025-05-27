# 🌿 OpenGrowBox Entitäten-Übersicht

Diese Seite dokumentiert alle relevanten Entitäten (ohne Geräte-Selects) aus der Integration.  
Jede Entität ist mit möglichen Werten oder Typen sowie dem initialen Wert angegeben.

---

## 🧩 Selects

### `OGB_PlantStage_<Raum>`
- **Beschreibung:** Pflanzenstadium
- **Werte:** `Germination`, `Clones`, `EarlyVeg`, `MidVeg`, `LateVeg`, `EarlyFlower`, `MidFlower`, `LateFlower`
- **Initialwert:** `Germination`

### `OGB_TentMode_<Raum>`
- **Beschreibung:** Zelt-Modus
- **Werte:** `VPD Perfection`, `In VPD Range`, `Targeted VPD`, `Drying`, `Disabled`
- **Initialwert:** `Disabled`

### `OGB_HoldVpdNight_<Raum>`
- **Beschreibung:** VPD nachts halten
- **Werte:** `YES`, `NO`
- **Initialwert:** `YES`

### `OGB_OwnWeights_<Raum>`
- **Beschreibung:** Eigene Gewichtssensoren verwenden
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_CO2_Control_<Raum>`
- **Beschreibung:** CO₂-Steuerung
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_MinMax_Control_<Raum>`
- **Beschreibung:** Min/Max Steuerung aktivieren
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_LightControl_<Raum>`
- **Beschreibung:** Lichtsteuerung
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_VPDLightControl_<Raum>`
- **Beschreibung:** Lichtsteuerung abhängig von VPD
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_DryingModes_<Raum>`
- **Beschreibung:** Trocknungsmodus
- **Werte:** `ElClassico`, `SharkMouse`, `DewBased`
- **Initialwert:** *(leer)*

### `OGB_MainControl_<Raum>`
- **Beschreibung:** Hauptsteuerungssystem
- **Werte:** `HomeAssistant`, `Node-RED`, `N8N`, `Self-Hosted`
- **Initialwert:** `HomeAssistant`

### `OGB_Hydro_Mode_<Raum>`
- **Beschreibung:** Hydro-Modus
- **Werte:** `Hydro`, `Plant-Watering`, `OFF`
- **Initialwert:** `OFF`

### `OGB_Hydro_Cycle_<Raum>`
- **Beschreibung:** Automatischer Hydro-Zyklus
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_AmbientControl_<Raum>`
- **Beschreibung:** Umgebungssensorik verwenden
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_AmbientBorrow_<Raum>`
- **Beschreibung:** Umgebungssensorik von anderen Raum übernehmen
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_OwnDeviceSets_<Raum>`
- **Beschreibung:** Eigene Geräteeinstellungen nutzen
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

### `OGB_Notifications_<Raum>`
- **Beschreibung:** Benachrichtigungen
- **Werte:** `Enabled`, `Disabled`
- **Initialwert:** `Disabled`

### `OGB_WorkMode_<Raum>`
- **Beschreibung:** Arbeitsmodus aktivieren
- **Werte:** `YES`, `NO`
- **Initialwert:** `NO`

---

## 🌡️ Sensors

### VPD & Klima
- `OGB_CurrentVPD_<Raum>` – *(vpd)* – `None`
- `OGB_AVGTemperature_<Raum>` – *(temperature)* – `None`
- `OGB_AVGDewpoint_<Raum>` – *(temperature)* – `None`
- `OGB_AVGHumidity_<Raum>` – *(humidity)* – `None`

### Umgebung
- `OGB_AmbientVPD_<Raum>` – *(vpd)* – `0.0`
- `OGB_AmbientTemperature_<Raum>` – *(temperature)* – `0.0`
- `OGB_AmbientDewpoint_<Raum>` – *(temperature)* – `0.0`
- `OGB_AmbientHumidity_<Raum>` – *(humidity)* – `0.0`

### Außenbereich
- `OGB_OutsiteTemperature<Raum>` – *(temperature)* – `0.0`
- `OGB_OutsiteDewpoint_<Raum>` – *(temperature)* – `0.0`
- `OGB_OutsiteHumidity_<Raum>` – *(humidity)* – `0.0`

### Licht
- `OGB_PPFD_<Raum>` – *(ppfd)* – `0.0`
- `OGB_DLI_<Raum>` – *(dli)* – `0.0`

### Pflanzzeit
- `OGB_PlantTotalDays_<Raum>` – *(days)* – `0`
- `OGB_TotalBloomDays_<Raum>` – *(days)* – `0`
- `OGB_ChopChopTime_<Raum>` – *(days)* – `0`
- `OGB_PlantFoodNextFeed_<Raum>` – *(Minutes)* – `0`

---

## ⏰ Zeiten

### Beleuchtungszeiten
- `OGB_LightOnTime_<Raum>` – `08:00:00`
- `OGB_LightOffTime_<Raum>` – `20:00:00`
- `OGB_SunRiseTime_<Raum>` – `00:00:00`
- `OGB_SunSetTime_<Raum>` – `00:00:00`

---

## 📌 Hinweis
- Ersetze `<Raum>` mit dem tatsächlichen Raumnamen deiner OpenGrowBox-Instanz.
- Alle Werte sind so definiert, wie sie im Python-Code initialisiert wurden.
