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

## 📅 Datumsfelder

### `OGB_GrowStartDate_<Raum>`
- **Beschreibung:** Startdatum des Growzyklus
- **Initialwert:** *(leer)*

### `OGB_BloomSwitchDate_<Raum>`
- **Beschreibung:** Datum des Übergangs zur Blütephase
- **Initialwert:** *(leer)*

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

### ⚙️ PID-Faktoren – VPD
- `OGB_ProportionalVPDFaktor_<Raum>` – **P-Faktor VPD** – `1.0 X` (0.0–5.0, Schritt 0.1)
- `OGB_IntegralVPDFaktor_<Raum>` – **I-Faktor VPD** – `0.01 X` (0.0–0.2, Schritt 0.01)
- `OGB_DerivativVPDFaktor_<Raum>` – **D-Faktor VPD** – `0.1 X` (0.0–2.0, Schritt 0.1)

### ⚙️ PID-Faktoren – Temperatur
- `OGB_ProportionalTempFaktor_<Raum>` – **P-Faktor Temperatur** – `5.0 X` (0.0–10.0, Schritt 0.5)
- `OGB_IntegralTempFaktor_<Raum>` – **I-Faktor Temperatur** – `0.05 X` (0.0–1.0, Schritt 0.05)
- `OGB_DerivativTempFaktor_<Raum>` – **D-Faktor Temperatur** – `0.5 X` (0.0–2.0, Schritt 0.1)

### ⚙️ PID-Faktoren – Luftfeuchtigkeit
- `OGB_ProportionalHumFaktor_<Raum>` – **P-Faktor Feuchtigkeit** – `5.0 X` (0.0–10.0, Schritt 0.5)
- `OGB_IntegralHumFaktor_<Raum>` – **I-Faktor Feuchtigkeit** – `0.02 X` (0.0–0.5, Schritt 0.02)
- `OGB_DerivativHumFaktor_<Raum>` – **D-Faktor Feuchtigkeit** – `0.1 X` (0.0–1.0, Schritt 0.1)

### 💧 Hydrosteuerung
- `OGB_HydroPumpDuration_<Raum>` – **Pumpdauer** – `0 Sek.` (0–300, Schritt 1)
- `OGB_HydroPumpIntervall_<Raum>` – **Intervall in Minuten** – `0 Min.` (0–1440, Schritt 1)

---


## 📌 Hinweis
- Ersetze `<Raum>` mit dem tatsächlichen Raumnamen deiner OpenGrowBox-Instanz.
- Alle Werte sind so definiert, wie sie im Python-Code initialisiert wurden.
