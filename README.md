# Israel EEZ habitats and vessel noise

Interactive map of cumulative underwater radiated noise from shipping in the Israeli EEZ,
shown together with IsraMarBio benthic and pelagic habitats and marine parks, reserves and MPAs.

**Live map:** https://YOUR-USERNAME.github.io/habitat-noise-map/

## What the map shows

| Layer | Description |
|---|---|
| Vessel noise (SEL) | Cumulative sound exposure level, dB re 1 µPa²·s, 21 Nov – 4 Dec 2026 (14 days), 0.01° grid. Bands: 63 Hz, 125 Hz, broadband; source-level models: RANDI 3.1 and JOMOPANS-ECHO |
| Benthic habitats | IsraMarBio habitat map, coloured by IOLR's vulnerability to physical damage (1 lowest – 4 highest; not sensitivity to noise), or by province. Each level can be shown or hidden |
| Pelagic habitats | Dolphin habitats (*Tursiops truncatus*, *Delphinus delphis*) |
| Parks, reserves and MPAs | Declared, declared (draft), approved, deposited and suggested areas. Each status can be shown or hidden |
| Water depth | IOLR 25 m hillshade, depth contours (from zoom 9), depth on click from EMODnet |
| Basemap | Esri World Imagery or Ocean basemap, with place labels |

Every layer has its own on/off switch and opacity slider. Clicking the map shows position, depth and
noise level at that point; clicking a habitat or reserve shows its attributes and the noise statistics
inside it (energetic mean SEL, maximum SEL, share of cells above the threshold).

## How the noise layer was computed

- **AIS:** ShipEcho exports, 21 Nov – 4 Dec 2026. Vessels without a valid AIS ship type or length were
  excluded; pings at anchor or moored were dropped; reported speeds inconsistent with the vessels'
  movement were replaced by the speed implied by their positions. Tracks resampled every 60 s.
- **Source levels:** RANDI 3.1 (Breeding et al. 1996) and JOMOPANS-ECHO (MacGillivray & de Jong 2021,
  JMSE 9:369), decidecade bands 20 Hz – 20 kHz, source depth 6 m.
- **Propagation:** N×2D Gaussian-beam ray tracing over EMODnet DTM 2024 (tile G8), 36 radials, range up to
  300 km, silt seabed (Rayleigh reflection), isovelocity 1520 m/s, Thorp absorption, water-column-averaged
  receiver, 1 km range smoothing.
- **SEL** = 10·log10(Σ energy) per cell, summed over all vessels and the whole 14-day period.

### Known limitations

- AIS comes from coastal receivers: coverage is reliable to about 25–30 km offshore, so the western EEZ is
  under-represented.
- The AIS export contains no positions below about 3 kn, so slow port and fishing activity is missing.
- JOMOPANS-ECHO's tug class (reference speed 3.7 kn) gives harbour tugs a large share of the energy near Haifa.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (Leaflet + PapaParse from cdnjs) |
| `sel_21nov-04dec_2026.csv` | Noise grid: `lat, lon, depth_m, SEL_<band>_<model>` |

To publish a new period, replace the CSV and update `selFile` and `selLabel` near the top of the script
in `index.html`.

## Data sources and credits

- Habitats, reserves, contours and hillshade: IsraMarBio, Israel Oceanographic and Limnological Research
  (M. Tom, H. Lubinevsky, M. Kanari; Ministry of Energy of Israel). Habitat method: Tom, Lubinevsky & Kanari
  (2023), *Environmental Monitoring and Assessment* 195:1068, doi:10.1007/s10661-023-11693-w.
  Loaded live from IOLR's public ArcGIS services.
- Bathymetry and depth values: EMODnet Bathymetry (DTM 2024).
- Imagery: Esri, Vantor, Earthstar Geographics, and the GIS User Community.
- AIS: ShipEcho (University of Haifa, Underwater Acoustic and Navigation Lab).
