# Athens MI Area Radio Frequencies

Amateur radio frequency reference for a **50-mile radius of Athens, MI** (Calhoun County).
Covers 2m and 70cm repeaters, simplex, SKYWARN/emergency, and NOAA weather frequencies.

Radio: **Yaesu FTM-300D** (C4FM/Fusion dual-band mobile)
Programming software: **ADMS-12** (free from Yaesu)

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

## ADMS-12 Import

The file `athens_mi_channels.csv` is formatted for import into **Yaesu ADMS-12**:

1. Download ADMS-12 free from Yaesu's website
2. Open ADMS-12 → click the **Memory** tab
3. Export one channel first to verify column order matches your version
4. **File → Import** → select `athens_mi_channels.csv`
5. Connect radio via USB → **Communications → Send to Radio**

> Channels marked **C4FM Fusion** (K8KZO, K8BMI) will work in digital DN mode on the FTM-300D.
> The W8DF D-STAR repeater will only work in analog FM mode on the FTM-300D (D-STAR is ICOM only).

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
