# bfs-fft-dct-data-picture
# Experimental Dataset: Boundary Detection via FFT-DCT & MNT-PCTA on Embedded MCUs

This repository provides the experimental image datasets used for evaluating and verifying the boundary detection algorithms (**FFT-DCT** and **MNT-PCTA**) across three hardware platforms: **PC**, **ESP32-CAM**, and **ESP32-PICO-P4** (`esp32_p4`).

---

## Repository Structure

```text
bfs-fft-dct-data-picture/
├── fft-dct.rar                    # Pre-collected dataset for FFT-DCT simulation
├── mnt-pcta-image.rar             # Pre-collected dataset for MNT-PCTA simulation
├── realtime_picture-fft-dct/      # Real-world captured dataset for FFT-DCT
│   ├── esp32-cam/                 # Processed data on ESP32-CAM (100, 300, 700 lux)
│   └── esp32_p4/                  # Processed data on ESP32-PICO-P4 (100, 300, 700 lux)
└── realtime_picture-mnt-pcta/     # Real-world captured dataset for MNT-PCTA
    ├── esp32-cam/                 # Processed data on ESP32-CAM (100, 300, 700 lux)
    └── esp32_p4/                  # Processed data on ESP32-PICO-P4 (100, 300, 700 lux)
