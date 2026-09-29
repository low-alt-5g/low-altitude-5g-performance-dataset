# Low-Altitude 5G Performance Dataset

This dataset was collected through UAV communication measurement experiments conducted over real-world commercial 5G networks. It covers different flight altitudes, flight speeds, flight environments, flight time periods, and 5G frequency bands. The dataset contains end-to-end performance metrics, including downlink throughput, uplink throughput, and round-trip time, together with synchronized cellular network parameters from the physical, MAC, and RRC layers.

---

## 1. Dataset Overview

The currently released data consist of processed Excel files:

- Data format: `.xlsx`
- Number of data files: **547**
- Number of directories: **42**, including 7 experiment directories and 35 measurement-condition directories
- Network type: commercial **5G SA**
- Number of mobile networks: **4**
- Main frequency bands: **n41, n78, and n79**

---

## 2. Data Collection Configuration

- **Measurement device:** Samsung Galaxy C55 5G
- **Measurement tools:** Accuver XCAL for collecting cellular network measurement data; Accuver XCAP for post-processing and parameter export
- **Flight platform:** DJI Matrice 400 (M400)
- **Timestamp:** The `TIME_STAMP` field uses the `yyyy-MM-dd HH:mm:ss.SSS` format and China Standard Time (Beijing Time, UTC+08:00)
- **Sampling interval:** The typical sampling interval of the `.xlsx` data is approximately 100 ms.

Accuver XCAL was used to collect the original logs during the field experiments. The original logs contain complete cellular network measurement information, but they are large and require specialized software to read. Therefore, the data released in this repository are not simply compressed copies of the original logs.

Based on the analysis requirements of the related paper, we used Accuver XCAP to extract the required parameters from the original logs and organized them into `.xlsx` files for convenient access and analysis.

---

## 3. Data Fields

The dataset contains multiple layers of 5G network measurement parameters, mainly including:

- **Time and location:** timestamps, GPS longitude, and GPS latitude
- **Network and cell information:** MCC, MNC, serving-cell PCI, NR-ARFCN, frequency band, bandwidth, carrier frequency, subcarrier spacing, and other parameters
- **End-to-end performance:** downlink throughput, uplink throughput, and RTT
- **Radio environment:** RSRP, RSRQ, SINR, path loss, and neighboring-cell signal quality
- **Physical and MAC layers:** RI, CQI, MIMO, number of spatial layers, MCS, modulation order, RB allocation, BWP, and PHY/MAC-layer downlink and uplink throughput
- **Uplink:** TA and PRACH, PUSCH, PUCCH, and SRS transmit power
- **Mobility:** RRC-layer information, including handover attempts, handover results, and handover duration

These parameters can be used to analyze end-to-end communication performance and support cross-layer correlation studies involving the PHY, MAC, and RRC layers.

The DL and UL files contain 51 fields, while the RTT files contain 40 fields. Each workbook contains one worksheet named `Sheet1`, with field names in the first row.

---

## 4. Measurement Scenarios

The experiments include two measurement scenarios: Scene A and Scene B.

### Scene A: Rural Experimental Scenario with Less Interference

Scene A is located in a rural area with relatively little interference and an open propagation environment. This scenario provides relatively stable radio conditions, reducing the effects of non-target factors on the measurement results. The effective analysis flight segments used in the related experiments are each approximately **1 km** long.

### Scene B: Real-World UAV Logistics Route Scenario

In Scene B, the route sequentially passes through three segments: `Rural segment → Isolation segment → Urban segment`. The effective analysis flight segments in the rural and urban areas are each approximately **1 km** long.

In this group of experiments, the route, flight altitude, and flight speed are kept constant. The data can be used to compare differences in propagation environments and network performance between the rural and urban segments, and to analyze network performance variations along the same segment across different dates and measurement time periods.

---

## 5. File and Directory Naming Conventions

The data are organized according to the following hierarchy:

```text
Experiment group → Measurement type and experimental conditions → Excel data files
```

The upper-level directories mainly describe the experimental scenario, route geometry, and control variables. The Excel file names further record the measurement type, propagation environment, flight conditions, measurement batch, number of valid runs, and mobile network identifier.

### Scene A File Name Example

```text
DL_RURAL_ALTITUDE100M_SPEED8MPS_MEASUREMENT01_RUNS04_MNC0.xlsx
```

### Scene B Time-of-Day Experiment File Name Example

```text
DL_RURALURBAN_ALTITUDE300M_SPEED14MPS_TIME10-12_1MONDAY_RUNS02_MNC0.xlsx
```

The meanings of the main fields are as follows:

| Field | Meaning |
|---|---|
| `DL` | Downlink throughput measurement |
| `UL` | Uplink throughput measurement |
| `RTT` | Round-trip time measurement |
| `Vertical` | Vertical flight, mainly used in directory names |
| `Straight` | Horizontal straight-line flight, mainly used in directory names |
| `RURAL` | Rural area |
| `URBAN` | Urban area |
| `RURALURBAN` | The route continuously passes through rural, isolation, and urban segments |
| `ALTITUDE100M` | Flight altitude of 100 m |
| `SPEED8MPS` | Flight speed of 8 m/s |
| `TIME10-12` | Measurement period from 10:00 to 12:00 |
| `1MONDAY` | Measurement conducted on Monday |
| `MEASUREMENT01` | The first independent measurement, covering the complete process from takeoff to landing |
| `RUNS04` | The file aggregates four valid one-way route runs |
| `MNCxx` | Corresponding mobile network identifier |

One `MEASUREMENT` represents a complete independent measurement process from takeoff to landing. A complete measurement process may contain multiple one-way route runs. `RUNSxx` indicates the number of valid one-way runs aggregated in the current file.

---

## 6. Data Directory Structure

| Directory | Experiment | Main Control Variables |
|---|---|---|
| `01_SceneA_Rural_Aerial_VaryingAltitude_Vertical` | Scene A vertical ascent and descent experiment near the base station | Altitude of 0–300 m |
| `02_SceneA_Rural_Aerial_VaryingAltitude_Straight` | Scene A horizontal straight-line flight experiment | Altitudes of 80 m and 120 m; speed of 8 m/s |
| `03_SceneA_Rural_Aerial_VaryingSpeed_Straight` | Scene A horizontal straight-line flight experiment | Speeds of 4, 8, and 12 m/s; altitude of 100 m |
| `04_SceneA_Rural_Ground_Baseline_Straight` | Scene A ground baseline experiment | Ground-to-low-altitude comparison; speed of 8 m/s |
| `05_SceneB_UrbanRural_Aerial_VaryingTimeOfDay_Straight` | Scene B continuous urban-rural low-altitude route experiment | Route segments and measurement time periods; altitude of 300 m and speed of 14 m/s |
| `06_SceneB_Urban_Ground_Baseline_Straight` | Scene B urban-segment ground baseline experiment | Ground-to-low-altitude comparison; speed of 8 m/s |
| `07_SceneB_Rural_Ground_Baseline_Straight` | Scene B rural-segment ground baseline experiment | Ground-to-low-altitude comparison; speed of 14 m/s |

Each experiment group is further divided into subdirectories according to DL, UL, and RTT measurements and the corresponding experimental conditions. For example:

```text
03_SceneA_Rural_Aerial_VaryingSpeed_Straight/
├── DL_Rural_Altitude100m_Speed4mps/
├── DL_Rural_Altitude100m_Speed8mps/
├── DL_Rural_Altitude100m_Speed12mps/
├── RTT_Rural_Altitude100m_Speed4mps/
├── RTT_Rural_Altitude100m_Speed8mps/
├── RTT_Rural_Altitude100m_Speed12mps/
├── UL_Rural_Altitude100m_Speed4mps/
├── UL_Rural_Altitude100m_Speed8mps/
└── UL_Rural_Altitude100m_Speed12mps/
```

---

## 7. Related Paper

This dataset corresponds to the following paper:

**Unveiling Low-Altitude 5G Performance: Linking Key Influencing Factors with UAV Flight Parameters**  
*Proceedings of the ACM SIGCOMM 2026 Conference*

https://doi.org/10.1145/3789240.3829198

If this dataset is helpful to your research, please cite the following paper:

```bibtex
@inproceedings{liu2026unveiling,
  title={Unveiling Low-Altitude 5G Performance: Linking Key Influencing Factors with UAV Flight Parameters},
  author={Liu, Xinzhe and Zhou, Jianer and Ni, Xiaoyong and Luo, Ke and Li, Zhenyu and Tao, Xiaofeng and Li, Weichao},
  booktitle={Proceedings of the ACM SIGCOMM 2026 Conference},
  pages={317--333},
  publisher={ACM},
  year={2026},
  doi={10.1145/3789240.3829198},
  url={https://doi.org/10.1145/3789240.3829198}
}
```
