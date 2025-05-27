# 🌿 OpenGrowBox Entitäten-Übersicht

This page documents all relevant entities (excluding device selects) from the integration.
Each entity is listed with its possible values or types and the initial value.

---
## 🧩 Selects

### `OGB_PlantStage_<Raum>`
- **Description:** Pflanzenstadium
- **Values:** `Germination`, `Clones`, `EarlyVeg`, `MidVeg`, `LateVeg`, `EarlyFlower`, `MidFlower`, `LateFlower`
- **Initial Value:** `Germination`

### `OGB_TentMode_<Raum>`
- **Description:** Zelt-Modus
- **Values:** `VPD Perfection`, `In VPD Range`, `Targeted VPD`, `Drying`, `Disabled`
- **Initial Value:** `Disabled`

### `OGB_HoldVpdNight_<Raum>`
- **Description:** VPD nachts halten
- **Values:** `YES`, `NO`
- **Initial Value:** `YES`

### `OGB_OwnWeights_<Raum>`
- **Description:** Eigene Gewichtssensoren verwenden
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_CO2_Control_<Raum>`
- **Description:** CO₂-Steuerung
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_MinMax_Control_<Raum>`
- **Description:** Min/Max Steuerung aktivieren
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_LightControl_<Raum>`
- **Description:** Lichtsteuerung
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_VPDLightControl_<Raum>`
- **Description:** Lichtsteuerung abhängig von VPD
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_DryingModes_<Raum>`
- **Description:** Trocknungsmodus
- **Values:** `ElClassico`, `SharkMouse`, `DewBased`
- **Initial Value:** *(leer)*

### `OGB_MainControl_<Raum>`
- **Description:** Hauptsteuerungssystem
- **Values:** `HomeAssistant`, `Node-RED`, `N8N`, `Self-Hosted`
- **Initial Value:** `HomeAssistant`

### `OGB_Hydro_Mode_<Raum>`
- **Description:** Hydro-Modus
- **Values:** `Hydro`, `Plant-Watering`, `OFF`
- **Initial Value:** `OFF`

### `OGB_Hydro_Cycle_<Raum>`
- **Description:** Automatischer Hydro-Zyklus
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_AmbientControl_<Raum>`
- **Description:** Umgebungssensorik verwenden
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_AmbientBorrow_<Raum>`
- **Description:** Umgebungssensorik von anderen Raum übernehmen
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_OwnDeviceSets_<Raum>`
- **Description:** Eigene Geräteeinstellungen nutzen
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

### `OGB_Notifications_<Raum>`
- **Description:** Benachrichtigungen
- **Values:** `Enabled`, `Disabled`
- **Initial Value:** `Disabled`

### `OGB_WorkMode_<Raum>`
- **Description:** Arbeitsmodus aktivieren
- **Values:** `YES`, `NO`
- **Initial Value:** `NO`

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

## 📅 Datumsfelder

### `OGB_GrowStartDate_<Raum>`
- **Description:** Startdatum des Growzyklus
- **Initial Value:** *(leer)*

### `OGB_BloomSwitchDate_<Raum>`
- **Description:** Datum des Übergangs zur Blütephase
- **Initial Value:** *(leer)*

---

## 🔢 Einstellbare Zahlenwerte

### 🌡️ Klima & VPD
- `OGB_LeafTemp_Offset_<Raum>` – **Offset Blatt-Temperatur** – `2.0 °C` (0.0–5.0, Schritt 0.1)
- `OGB_VPDTarget_<Raum>` – **VPD-Zielwert** – `0.0 kPa` (0.0–5.0, Schritt 0.1)
- `OGB_VPDTolerance_<Raum>` – **VPD-Toleranzbereich** – `0.1 %` (0.0–25.0, Schritt 0.1)
- `OGB_TemperatureWeight_<Raum>` – **Gewichtung Temperatur für Steuerung** – `1.0 X` (0.0–2.0, Schritt 0.1)
- `OGB_HumidityWeight_<Raum>` – **Gewichtung Luftfeuchtigkeit für Steuerung** – `1.0 X` (0.0–2.0, Schritt 0.1)

### 🔒 Klima-Grenzwerte
- `OGB_MinTemp_<Raum>` – **Minimale Temperatur** – `0 °C` (0.0–35, Schritt 0.25)
- `OGB_MaxTemp_<Raum>` – **Maximale Temperatur** – `0 °C` (0.0–35, Schritt 0.25)
- `OGB_MinHum_<Raum>` – **Minimale Luftfeuchtigkeit** – `0 %` (0.0–100, Schritt 0.25)
- `OGB_MaxHum_<Raum>` – **Maximale Luftfeuchtigkeit** – `0 %` (0.0–100, Schritt 0.25)

### 🫁 CO₂ Steuerung
- `OGB_CO2MinValue_<Raum>` – **CO₂ Minimum** – `400 ppm` (0–2000, Schritt 5)
- `OGB_CO2MaxValue_<Raum>` – **CO₂ Maximum** – `400 ppm` (0–2000, Schritt 5)
- `OGB_CO2TargetValue_<Raum>` – **CO₂ Zielwert** – `400 ppm` (0–2000, Schritt 5)

### 🌱 Pflanzenbezogen
- `OGB_PlantsCount_<Raum>` – **Pflanzenanzahl** – `0` (0–10, Schritt 1)
- `OGB_BreederBloomDays_<Raum>` – **Vorgabe Breeder Blütetage** – `0 Tage` (0–150, Schritt 1)
- `OGB_PlantFoodIntervall_<Raum>` – **Düngerintervall** – `60 Minuten` (0–60000, Schritt 1)

### 💧 Hydrosteuerung
- `OGB_HydroPumpDuration_<Raum>` – **Pumpdauer** – `0 Sek.` (0–300, Schritt 1)
- `OGB_HydroPumpIntervall_<Raum>` – **Intervall in Minuten** – `0 Min.` (0–1440, Schritt 1)

---


## 📌 Hinweis
- Ersetze `<Raum>` mit dem tatsächlichen Raumnamen deiner OpenGrowBox-Instanz.
- Alle Values sind so definiert, wie sie im Python-Code initialisiert wurden.
