# Vizualizácia energetických údajov pre mesto Nitra

**Podklady k bakalárskej práci:** Vizualizácia údajov v reálnom čase (UKF v Nitre).

## Dataset
- **Zdroj:** European Commission, Joint Research Centre, Photovoltaic Geographical Information System (PVGIS 5.3).
- **Lokalita:** Nitra, Slovensko; 48.30763° N, 18.08453° E.
- **Obdobie:** rok 2023; 8 760 hodinových riadkov (UTC).
- **Model:** fotovoltická zostava 1 kWp, sklon 35°, orientácia na juh, straty 14 %.
- **Súbory:** [CSV](data/nitra_pvgis_2023.csv), [pôvodný JSON](data/nitra_pvgis_2023_original.json), [metadáta](data/metadata.json).

## Význam stĺpcov CSV
| Stĺpec | Jednotka | Význam |
|---|---|---|
| timestamp_utc | UTC | Čas záznamu |
| pv_power_w_model | W | Modelovaný FV výkon, **nie meranie elektrárne** |
| beam_irradiance_w_m2 | W/m² | Priama zložka žiarenia |
| diffuse_irradiance_w_m2 | W/m² | Difúzna zložka žiarenia |
| reflected_irradiance_w_m2 | W/m² | Odrazená zložka žiarenia |
| total_irradiance_w_m2_derived | W/m² | Súčet predchádzajúcich troch zložiek |
| sun_height_deg | ° | Výška Slnka |
| air_temperature_c | °C | Teplota vo výške 2 m |
| wind_speed_m_s | m/s | Vietor vo výške 10 m |

Historické hodinové údaje budú použité na tvorbu interaktívnych grafov a na simulované prehrávanie časového radu. **Nejde o live stream ani o reálne údaje o spotrebe elektriny celého mesta.**

## Pôvod a reprodukovateľnosť
- [Dokumentácia PVGIS API](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/using-pvgis-5/api-non-interactive-service_en).
- Všetky parametre, URL a dátum stiahnutia sú v súbore `data/metadata.json`.
- Po spustení GitHub Actions `Download and publish Nitra PVGIS dataset` vzniknú nové overené súbory.

Data and calculations based on PVGIS — © European Union, Joint Research Centre.
