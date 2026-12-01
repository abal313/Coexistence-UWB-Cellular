[README.md](https://github.com/user-attachments/files/35683192/README.md)
# System-Level 6G (IMT-2030) and UWB Spectrum Coexistence Simulator

**Author:** Abolfazl Alizadeh (*Department of Electrical Engineering, Ferdowsi University of Mashhad*)  
**Status:** Active Faculty-Supervised Research & Patent Disclosure Project

> **Note on Source Code Availability:**  
> *Due to an ongoing faculty-supervised patent disclosure and pending conference publication at Ferdowsi University of Mashhad, the full 32-module MATLAB source code is currently maintained in a private repository. A technical overview of the simulation architecture, standards compliance, and benchmark simulation figures are provided below. Source code access can be granted to academic evaluation committees upon request.*

---

## Executive Overview
Ultra-Wideband (UWB) radios operating in Channel 9 ($f_c = 7.9872\text{ GHz}$, $B = 499.2\text{ MHz}$) face direct co-channel overlap with the candidate $7.125\text{--}8.4\text{ GHz}$ upper mid-band targeted for **IMT-2030 (6G)** macro-cellular deployments. This project implements a modular Monte Carlo system-level MATLAB simulator quantifying time-scheduled downlink beamforming interference from a 19-site (57-sector) cellular network onto ground-level IEEE 802.15.4z UWB receivers.

| Parameter | Simulated Value |
| :--- | :--- |
| **Cellular Layout** | 19 sites, 57 sectors (3GPP TR 38.901 Urban Macro - UMa) |
| **Inter-Site Distance (ISD)** | $500\text{ m}$ ($570$ active cellular UEs per operator, $10$/sector) |
| **Carrier Frequency & Bandwidth** | $8.0\text{ GHz}$ ($200\text{ MHz}$ single operator; $2 \times 100\text{ MHz}$ dual operator) |
| **TDD Frame Structure** | `DDDDU` ($30\text{ kHz}$ SCS, $T_{\text{slot}} = 0.5\text{ ms}$) |
| **3D AAS Antenna Array** | ITU-R M.2101 planar array ($32.2\text{ dBi}$ peak gain, $49\text{ dBm}$ sector TRP) |
| **UWB Victim Receiver** | Channel 9 ($499.2\text{ MHz}$ BW, $7\text{ dB}$ NF, $-80.02\text{ dBm}$ noise floor, $I_{\text{drop}} = -58.8\text{ dBm}$) |
| **Traffic Queuing Model** | 3GPP FTP Model 1 ($F = 0.5\text{ MB}$, swept across $\rho \in \{0.10, 0.20, 0.50, 1.00\}$) |

---

## Benchmark Simulation Results

### 1. Multi-Cell Reference Layout & Spatial Interference Regimes
![19-Site Layout](figures/fig1_19site_hexagonal_deployment.png)
![Spatial CDF and Per-Location Stats](figures/fig2_spatial_location_statistics_and_cdf.png)

- **Bimodal Interference Distribution:** Across $52\%\text{--}68\%$ of time slots ($20\%$ TDD uplink slots plus $32\%\text{--}48\%$ weak side-lobe downlink slots), aggregate cellular interference remains at or below the $-80.02\text{ dBm}$ UWB noise floor (pooled baseline linear mean $\approx -52.0\text{ dBm}$). However, upper tail percentiles ($>80\%$) reach $p_{95} = -49.8\text{ dBm}$ and $p_{99} = -35.0\text{ dBm}$ at exposed locations (`loc 1`), where $12\%$ of slots exceed the $-58.8\text{ dBm}$ UWB packet-drop threshold, reducing a $K=4$ packet handshake completion probability to $P_{\text{succ}} = (0.88)^4 = 59.9\%$.

### 2. Deterministic Main-Lobe Collisions & Traffic Load Collapse
![Main-Lobe Collision at 40m](figures/fig3_main_lobe_collision_time_series_40m.png)
![Traffic Load Sensitivity](figures/fig4_network_traffic_load_sensitivity.png)

- **Main-Lobe Spikes at Close Range ($40\text{ m}$ 2D):** When the central gNB round-robin scheduler serves a co-aligned cellular UE ($7.6\%$ of slots), the $32.2\text{ dBi}$ main beam strikes the UWB receiver at $-5.8\text{ dBm}$ (driving post-processing SINR to $-47.0\text{ dB}$), while side-lobe slots ($24.4\%$) plateau around $-51.2\text{ dBm}$ ($	ext{SINR} = -1.6\text{ dB}$).
- **Network Load Sensitivity ($\rho = 10\% \to 100\%$):** As active downlink load increases from $10\%$ to $100\%$, median interference rises from $-90.3\text{ dBm}$ to $-69.0\text{ dBm}$, and the fraction of downlink slots compliant with the ITU-R $I/N = -6\text{ dB}$ ($-86\text{ dBm}$) protection criterion collapses from $\sim 60\%$ to $0\%$.

### 3. Dual-Operator Tower Sharing & The "Hidden Beam" Failure of LBT
![Dual-Operator Time Series](figures/fig5_dual_operator_interference_time_series.png)
![Dual-Operator Empirical CDF](figures/fig6_dual_operator_empirical_cdf.png)

- **Uncoordinated Dual-Operator Coexistence:** When two operators share the 19 towers on adjacent $100\text{ MHz}$ carriers within UWB Channel 9 ($46\text{ dBm}$ TRP each), temporal densification ($52.5\%$ of slots above noise floor globally) and in-band power superposition raise global linear mean interference to $-46.1\text{ dBm}$ ($p_{95} = -47.4\text{ dBm}$, $p_{99} = -33.6\text{ dBm}$), dropping 4-packet UWB transaction reliability to $P_{\text{succ}} = (0.85)^4 = 52.2\%$.
- **Failure of Autonomous Listen-Before-Talk (LBT):** Because unsynchronized $200\ \mu\text{s}$ IEEE 802.15.4z HRP frames cross $500\ \mu\text{s}$ 5G/6G slot boundaries with a $40\%$ probability, Clear Channel Assessment (CCA) during a quiet slot only yields $P_{\text{succ, LBT}} \approx (1 - 0.40 \times 0.15)(0.85)^3 = 57.7\%$, motivating proactive RAN-assisted coordination.
