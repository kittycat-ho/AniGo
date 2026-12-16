# AniGo
**Real-Time Animal Activity and Crowd-Aware Zoo Route Recommendation System**

AniGo is an ACDT × STDT Grand Project prototype by Team A-3, Group 11. It combines visitor-preference information, sensor-based monitoring, and route-planning logic for Seoul Children's Grand Park Zoo.

> **Scope:** The physical prototype covers three scale-model zones (Beast/Lion, Kid/Rabbit, and Monkey). The website represents seven zones, but the other four do not have live sensor nodes. The system has not been deployed at the actual zoo with real visitors or animals.

## Repository structure

```text
AniGo/
├── README.md
├── data/
│   ├── raw/
│   │   ├── survey_round1_151/
│   │   ├── survey_round2_155/
│   │   └── sensor_sessions/
│   │       ├── 2026-12-08/
│   │       └── 2026-12-09/
│   ├── processed/
│   ├── data_sheet.pdf
│   └── labelling_protocol.pdf
├── baseline/       # Non-ML rule and evaluation
├── model/          # Training code/notebook, model artifact if applicable, model_card.md
├── device/         # ESP32 firmware, wiring_diagram.pdf, parts_list.csv
├── logs/
│   ├── loop_log.csv
│   ├── session_level_comparison_1_13.csv
│   └── node_uptime_summary.csv
├── docs/
│   ├── final_report.pdf
│   ├── failure_log.pdf
│   └── safety_privacy_check.pdf
└── demo/
    ├── demo_video.mp4
    └── slides.pdf
```

## Quick start

### Requirements
- A modern web browser.
- The committed web application source and its required configuration.
- For hardware testing: compatible ESP32 boards, sensors, OLED displays, wiring, and separate servo power supply as documented in `device/`.

### Web application
1. Clone the repository:
   ```bash
   git clone https://github.com/kittycat-ho/AniGo.git
   cd AniGo
   ```
2. Follow the exact installation and start commands in the web application's source folder.
3. Add the required Firebase configuration using the project's local configuration method. Never commit passwords, private keys, tokens, or service-account credentials.
4. Start the application and open the local URL shown by its development server.
5. If Firebase is unavailable, use the documented offline/demo mode if the code provides one.

**Repository maintainer:** Before tagging `v1.0-final`, replace the generic instructions above with the actual commands and dependency versions used by this project. Do not assume a package manager or script that is not present in the source.

### Physical prototype
1. Check the wiring against `device/wiring_diagram.pdf` and `device/parts_list.csv`.
2. Upload the final firmware from `device/` to the corresponding ESP32 boards.
3. Power the ESP32 boards and servos according to the wiring guide. The servo uses a power supply separate from the ESP32.
4. Connect the devices to the approved Wi-Fi network and configured Firebase project.
5. Open the web/admin application and verify that live zone readings update.
6. Use the scale model and staged test objects to trigger an input; verify the corresponding OLED or web output. Do not conduct unapproved tests with visitors or animals.

The final repository must document the actual firmware filename, board settings, library versions, Firebase setup, and build/upload steps in `device/README.md`.

## System overview

AniGo follows a **Sense–Learn–Decide–Act–Measure** loop.

- **Sense:** ESP32 nodes collect ultrasonic distance/occupancy indications, PIR motion indications, and (on the Kid/Rabbit node) a sound-level measurement.
- **Learn/estimate:** The final survey-based preference model uses the second survey round (155 responses). Survey-derived estimates are distinct from live sensor measurements.
- **Decide:** The web application considers visitor selections, crowd estimates/readings, animal-activity status, walking distance, and available time.
- **Act:** The visitor website displays a recommended route; OLED displays provide local status and warnings.
- **Measure:** Sensor readings and loop/session records support monitoring and evaluation.

### Thresholds and interpretation
- The website moves a zone later in the route when its predicted crowd index is **0.67 or higher**. This is an application-level route threshold.
- The deployed firmware's ultrasonic crowd classes use operational count boundaries of **3, 6, and 9 detected sections**. These are different from the website's 0.67 route threshold.
- The report describes a sound-warning threshold of **350** (scaled microphone value). Verify the final firmware's deployed threshold and hysteresis settings before reproducing the device.
- Sensor-derived crowd indices are measurements on a scale model, not independently verified counts of actual zoo visitors.

## Data and provenance

### Surveys
- **Round 1:** 151 responses. This initial survey was not used to train the final Bayesian model.
- **Round 2:** 155 responses. The redesigned survey included visitor context, preferred arrival time and zones, season/day preferences, expected stay duration, and responses to crowded or adverse-weather conditions. This round was used for the final survey-based model.
- **Total collected:** 306 responses across both rounds. The final model's survey dataset is **N = 155**, not 306.

Survey responses represent stated preferences and intended behaviour, not actual visitor counts, observed crowd density, or verified arrival behaviour. A survey-derived “peak congestion” index must not be described as measured real-world congestion.

### Sensor records
The report describes 117 prototype sensor records across two testing sessions and three zones:
- Beast/Lion: 40
- Kid/Rabbit: 29
- Monkey: 48

`logs/session_level_comparison_1_13.csv` contains 13 fully covered, five-minute comparison sessions (all three nodes reporting). It is a session-level summary, not a per-scan loop log.

### Limitations
- The prototype was tested on a scale model, not at the zoo.
- The physical prototype covers three zones; the website represents seven.
- Seasonal/day-type patterns are survey-based and were not validated with long-term on-site sensor observations.
- Sensor-derived crowd classifications are not independently verified visitor counts.
- The 13 FULL_ACTIVE rows do not contain every scan completed by the firmware.

## Model vs. baseline

| Task | Bayesian model | Non-ML baseline | Test size | Result |
|---|---:|---:|---:|---|
| Visit-time Top-1 accuracy | 0.171 | 0.171 | 13 respondents | Tie |
| Must-see-zone Top-3 hit rate | 0.662 | 0.690 | 20 respondents | Model lower by 0.028 |

The reported 95% confidence interval for the Top-3 difference (model minus baseline) is -0.111 to 0.000. The results do not demonstrate that the Bayesian model outperformed the baseline.

A separate descriptive comparison of 117 sensor records reported MAE = 0.2440, RMSE = 0.2673, and crowd-classification agreement = 56.41%. This compares survey-based crowd predictions with sensor-derived labels, not independently verified visitor counts; it is not a test of the complete live sensor-integrated system.

## Logs and measured performance

`logs/loop_log.csv` must contain **one row per actual firmware scan/loop cycle**, with the original timestamp and device-level readings/outputs. Export it from the original device/Firebase logging source. Do not create extra rows by repeating or interpolating five-minute aggregates.

The 13 FULL_ACTIVE five-minute rows belong in `logs/session_level_comparison_1_13.csv`, not as a replacement for `loop_log.csv`.

The final report describes a 9 December unattended run of up to 164 minutes, 3,049 logged scans across three nodes, 93.3% five-minute logging uptime (70/75 expected records), approximately 2-second end-to-end response latency averaged over three repeats, and 27 correct warning responses in 30 staged trials. Keep the original logs/test records as evidence for these figures.

## Privacy and safety

- The prototype uses no camera.
- The microphone processing is described as extracting a short-window loudness value; raw audio is not stored or transmitted.
- The device sends derived values/status rather than images or identifying information.
- Tests used a scale model and staged objects, not real visitors or animals.
- The report notes that TLS certificate verification is disabled in the demo firmware and credentials are stored in firmware. This is not suitable for public deployment. Replace demo credentials and enable certificate verification before deployment.
- Obtain required institutional and partner approvals before collecting data from people or deploying the system.

## Reproducibility checklist

- [ ] Final web app, logger, baseline, model/training code, route logic, and ESP32 firmware are committed.
- [ ] Exported model artifact is included if used by the implementation.
- [ ] Original survey exports and original sensor-session files are in `data/raw/`.
- [ ] Cleaned/derived datasets and transformation notes/scripts are in `data/processed/`.
- [ ] `data_sheet.pdf` and `labelling_protocol.pdf` are included.
- [ ] Actual per-cycle `logs/loop_log.csv` and supporting session/uptime summaries are included.
- [ ] Wiring diagram, parts list, and device setup instructions are included.
- [ ] Final report, failure log, and safety/privacy check are included.
- [ ] Final presentation slides (PDF) and demo video (3 minutes or less) are included.
- [ ] Third-party code, libraries, datasets, images, and assets are credited with their applicable licences.
- [ ] A teammate unfamiliar with the project can reproduce the demo by following this README.

## Credits and licences

AniGo — Team A-3, Group 11, Hanyang University ACDT × STDT Grand Project.

Add the team members' names and contributions, and list licences for third-party libraries, code, datasets, images, and other assets. Confirm the repository licence with the whole team and course requirements before adding a `LICENSE` file.
