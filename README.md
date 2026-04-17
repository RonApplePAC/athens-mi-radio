# Athens MI Area Radio Frequencies

Amateur radio frequency reference for a **50-mile radius of Athens, MI** (Calhoun County).
Covers HF calling, 6m, 10m, 2m, and 70cm repeaters, simplex, SKYWARN/emergency, and NOAA weather.

| Radio | File | Software |
|---|---|---|
| Yaesu FTM-300D (2m/70cm mobile) | `athens_mi_channels.csv` | ADMS-12 (free from Yaesu) |
| Yaesu FT-857D (HF/6m/2m/70cm) | `ft857d_channels.csv` | ADMS-4 (free from Yaesu) |

---

## Repeaters — 2 Meter (146/147 MHz)

| CH | Name | Freq (MHz) | Offset | PL Tone | Call | Location | Notes |
|----|------|-----------|--------|---------|------|----------|-------|
| 1 | W8HVG | 145.150 | -600 | 94.8 | W8HVG | Battle Creek | Calhoun Co. |
| 2 | W8DF-DS | 146.790 | -600 | none | W8DF | Battle Creek | D-STAR (FM-only on FTM-300D) |
| 3 | KD8RHB | 147.120 | +600 | 186.2 | KD8RHB | Battle Creek | Calhoun Co. |
| 4 | SKYWRN-K | 147.000 | +600 | none | — | Kalamazoo | SKYWARN net frequency |
| 5 | K8KZO | 147.040 | +600 | 94.8 | K8KZO | Kalamazoo | **C4FM Fusion** / Wires-X |
| 6 | WD8KAF | 147.300 | +600 | 100.0 | WD8KAF | Coldwater | Branch Co. |
| 7 | W8JXN | 146.880 | -600 | 100.0 | W8JXN | Jackson | Has built-in NWS weather alert |

## Repeaters — 70 cm (440–450 MHz)

| CH | Name | Freq (MHz) | Offset | PL Tone | Call | Location | Notes |
|----|------|-----------|--------|---------|------|----------|-------|
| 8 | KB7YQY | 442.350 | +5M | none | KB7YQY | Battle Creek | EchoLink |
| 9 | K8BMI | 442.725 | +5M | 94.8 | K8BMI | Hastings | Barry Co. EOC, **C4FM Fusion** |
| 10 | W8DF-UH | 442.763 | +5M | none | W8DF | Battle Creek | Calhoun Co. |
| 11 | WD8KAF-U | 443.300 | +5M | 123.0 | WD8KAF | Coldwater | Branch Co. |
| 12 | W8DF-U2 | 443.950 | +5M | none | W8DF | Battle Creek | Calhoun Co. |
| 13 | SKYWRN-U | 444.050 | +5M | 131.8 | — | Kalamazoo | **SKYWARN** designated 70cm |
| 14 | K8KZO-U | 444.875 | +5M | 94.8 | K8KZO | Kalamazoo | **C4FM Fusion** / Wires-X |

## Simplex

| CH | Name | Freq (MHz) | Notes |
|----|------|-----------|-------|
| 15 | CALL-2M | 146.520 | National 2m calling frequency |
| 16 | CALL-70 | 446.000 | National 70cm calling frequency |
| 20 | SPLX-2M | 146.460 | Alternate 2m simplex |

## Emergency / ARES / SKYWARN

| CH | Name | Freq (MHz) | Notes |
|----|------|-----------|-------|
| 17 | MI-SEOC | 145.760 | Michigan State EOC (WS8EOC) — statewide |
| 4 | SKYWRN-K | 147.000 | Kalamazoo SKYWARN 2m net |
| 13 | SKYWRN-U | 444.050 | Kalamazoo SKYWARN 70cm (PL 131.8) |

Standard ARES/RACES simplex: **146.520** (2m) / **446.000** (70cm)

## NOAA Weather Radio

| CH | Station | Freq (MHz) | Transmitter | Counties Covered |
|----|---------|-----------|-------------|-----------------|
| 18 | WX-WWF34 | **162.475** | Plainwell, MI | Allegan, Barry, Berrien, Branch, **Calhoun**, Cass, **Kalamazoo**, St. Joseph, Van Buren |
| 19 | WX-WXK81 | 162.550 | Onondaga, MI | Eaton, Ingham, Jackson area |

**Primary weather frequency: 162.475 (WWF34)** — covers most of the 50-mile radius.

---

## Programming

### FTM-300D → ADMS-12 (`athens_mi_channels.csv`)
1. Download ADMS-12 free from Yaesu's website
2. Open ADMS-12 → click the **Memory** tab
3. Export one channel first to verify column order matches your version
4. **File → Import** → select `athens_mi_channels.csv`
5. Connect radio via USB → **Communications → Send to Radio**

> Channels marked **C4FM Fusion** (K8KZO, K8BMI) will work in digital DN mode on the FTM-300D.
> The W8DF D-STAR repeater will only work in analog FM mode on the FTM-300D (D-STAR is ICOM only).

### FT-857D → ADMS-4 (`ft857d_channels.csv`)
1. Download ADMS-4 free from Yaesu's website
2. Open ADMS-4 → click the **Memory** tab
3. Export one channel first to verify column order matches your version
4. **File → Import** → select `ft857d_channels.csv`
5. Connect radio via CAT cable → **Communications → Send to Radio**

### FT-857D Channel Summary (35 channels)

| CH | Name | Freq (MHz) | Mode | Notes |
|----|------|-----------|------|-------|
| 1 | 160m-LSB | 1.900 | LSB | 160m regional/evening |
| 2 | 75m-LSB | 3.900 | LSB | 75m regional ragchew |
| 3 | MI-ARES75 | 3.985 | LSB | Michigan ARES 75m primary |
| 4 | 40m-LSB | 7.200 | LSB | 40m SSB calling |
| 5 | MI-ARES40 | 7.185 | LSB | Michigan ARES 40m primary |
| 6 | 40m-ALT | 7.290 | LSB | 40m alternate calling |
| 7 | 20m-USB | 14.225 | USB | 20m SSB calling |
| 8 | NATL-ARES | 14.265 | USB | National ARES/RACES HF |
| 9 | 20m-MARI | 14.300 | USB | Maritime mobile net |
| 10 | 15m-USB | 21.425 | USB | 15m SSB calling |
| 11 | 10m-USB | 28.400 | USB | 10m SSB calling |
| 12 | 10m-FM | 28.885 | FM | 10m FM simplex |
| 13 | 10m-CALL | 29.600 | FM | 10m FM national calling |
| 14 | 6m-USB | 50.125 | USB | 6m SSB calling — "magic band" |
| 15 | 6m-FM | 52.525 | FM | 6m FM national calling |
| 16–22 | 2m repeaters | 145–147 MHz | FM | Same as FTM-300D channels 1–7 |
| 23–29 | 70cm repeaters | 442–444 MHz | FM | Same as FTM-300D channels 8–14 |
| 30 | CALL-2M | 146.520 | FM | National 2m simplex calling |
| 31 | CALL-70 | 446.000 | FM | National 70cm simplex calling |
| 32 | MI-SEOC | 145.760 | FM | Michigan State EOC |
| 33 | WX-WWF34 | 162.475 | FM | NOAA Weather — primary |
| 34 | WX-WXK81 | 162.550 | FM | NOAA Weather — Jackson/Eaton |
| 35 | SPLX-2M | 146.460 | FM | Alternate 2m simplex |

> **Note on 6m and 10m repeaters:** No permanent FM repeaters were found in the immediate Athens area for these bands. Activity on 6m and 10m is propagation-dependent — use the simplex/calling frequencies and monitor when conditions open up.

---

## Sources

- [MIARC SW Quadrant Directory](https://www.miarc.com/repeaterDir.php?parm1=Quadrant&parm2=SW)
- [RepeaterBook — Calhoun County](https://www.repeaterbook.com/repeaters/location_search.php?type=county&state_id=26&loc=Calhoun)
- [RepeaterBook — Kalamazoo](https://www.repeaterbook.com/repeaters/location_search.php?state_id=26&type=city&loc=Kalamazoo)
- [NOAA WWF34 — Plainwell MI](https://www.nws.noaa.gov/nwr/coverage/site2.php?Site=WWF34&State=MI)
- [Michigan SKYWARN Repeaters](https://www.repeaterbook.com/repeaters/feature_search.php?state_id=26&type=SKYWARN)
- [W8JXN — Jackson](http://w8jxn.org/)
- [K8KZO — Kalamazoo](https://k8kzo.com/repeaters-and-nets/)
- [K8BMI — Barry County](https://k8bmi.wordpress.com/)
