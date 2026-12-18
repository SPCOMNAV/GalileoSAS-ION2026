# GalileoSAS-ION2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25364512.svg)](https://doi.org/10.5281/zenodo.25364512)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-blue.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

GalileoSAS-ION2026 provides synchronized E1 and E6 snapshots for evaluating the Galileo Signal Authentication Service (SAS) with live signals. The SPCOMNAV research group recorded the signals at the Universitat Autònoma de Barcelona (UAB), Spain, using the SnapSyncGNSS platform.

Each pair of snapshots is accompanied by the corresponding Re-Encrypted Code Sequences (RECS) and disclosed TESLA keys, allowing researchers to reproduce the authentication results offline without access to the experimental RECS server.

The June recordings illustrate range authentication on E6-C and auxiliary-range authentication on E1-B for the two Galileo L3 satellites. The September recording covers five satellites during the selective encryption window associated with Jammertest 2026 and allows an authenticated position to be computed.

## Capture sessions

Snapshot IDs are listed in E6/E1 order. Duration and sample count are per band. Other satellites may also be visible in the recordings.

| Session directory | Satellites used for authentication | Snapshot IDs (E6 / E1) | Duration | Complex samples | SASlib |
| --- | --- | --- | ---: | ---: | --- |
| [E14_2026-06-20](E14_2026-06-20/) | E14 | 0741 / 0742 | 100 ms | 2000000 | [v1.1.1](https://doi.org/10.5281/zenodo.25309589) |
| [E18_2026-06-23](E18_2026-06-23/) | E18 | 0755 / 0756 | 100 ms | 2000000 | [v1.1.1](https://doi.org/10.5281/zenodo.25309589) |
| [PVT_2026-09-16](PVT_2026-09-16/) | E06, E18, E21, E23, E36 | 1109 / 1110 | 250 ms | 5000000 | [v1.2.1](https://doi.org/10.5281/zenodo.25310174) |

## Directory structure

Each session directory contains the following seven subdirectories.

| Directory | Contents |
| --- | --- |
| `snapshots/` | Synchronized E1 and E6 IQ samples and their SigMF metadata |
| `recs/` | Re-Encrypted Code Sequence (RECS) containers (`.RCS`) |
| `tesla_keys/` | Original and converted TESLA-key JSON files |
| `assistance_data/` | Almanacs and broadcast ephemerides. September also includes BGD data, their signature and IONEX maps. |
| `config/` | SASlib processing configurations (JSON). Filenames include the version, v1.1.1 for June and v1.2.1 for September. |
| `expected_results/` | Default SASlib authentication and correlation results (JSON). September also includes the position solution. |
| `figures/` | Encrypted Code Sequence (ECS) correlation and E1-B/E6-C peak-comparison PDFs |

## Snapshot format and metadata

SnapSyncGNSS recorded the two bands using Nuand bladeRF 2.0 micro SDRs. Each binary `.sigmf-data` file is paired with a `.sigmf-meta` JSON file with the same base name.

| Acquisition parameter | E1 | E6 |
| --- | ---: | ---: |
| Sampling rate | 20 Msps | 20 Msps |
| Configured center frequency | 1575420000 Hz | 1278750000 Hz |
| Configured RF bandwidth | 10000000 Hz | 10000000 Hz |
| Hardware trigger role | Slave | Master |

The configured RF bandwidth is the nominal two-sided bandwidth of the complex signal. The SigMF datatype `ci16_le` specifies interleaved I and Q components in the order `I0, Q0, I1, Q1, ...`. Each component is a little-endian signed 16-bit integer, so each complex sample occupies 4 bytes. The native bladeRF SC16 Q11 representation has 12 valid bits per component. Divide each stored value by 2048 to obtain its normalized value.

The [recording extension](recording.sigmf-ext.md) defines the additional SigMF fields. `recording:paired_recording` points to the companion file relative to the metadata file. `recording:controller_datetime` is the controller’s UTC label. It does not establish the time of the first sample in the distributed snapshot. The antenna reference coordinates are in `core:geolocation` (ITRF2020, epoch 2025.4, ellipsoidal height).

## Authentication material

Each session includes one `.RCS` file per satellite listed above. The TESLA keys are supplied in their original JSON format and in the `*_converted.json` files used by SASlib.

**E18 on 23 June.** The TESLA filenames retain the prefix `tesla_keys_757` even though the snapshot IDs are 0755 and 0756. Both configurations use `tesla_keys_757_20260623_1219_converted.json`. SASlib selects the key by epoch, so keep the original filenames.

Offline processing reproduces the authentication decisions using previously disclosed keys. The files alone cannot establish signal freshness or prove that reception preceded key disclosure.

## Offline processing

1. Follow the installation instructions for [SASlib v1.1.1](https://github.com/SPCOMNAV/GalileoSASlib/tree/v1.1.1#processing-a-dataset-offline) for June or [SASlib v1.2.1](https://github.com/SPCOMNAV/GalileoSASlib/tree/v1.2.1#processing-a-dataset-offline) for September.
2. Copy the selected session directory into `data/` at the root of the corresponding SASlib checkout. Keep its name and directory structure unchanged.
3. Run the pipeline from the SASlib root. For example, to process the full E14 recording, use

   ```bash
   python scripts/run_pipeline.py data/E14_2026-06-20/config/E14_2026-06-20_saslib_v1.1.1.json
   ```

The default configurations process the full snapshots. To reproduce the June results presented at ION GNSS+ 2026, select the configurations ending in `_ION2026.json`. Each window starts at the same zero-based sample index in both distributed files.

| Session | SASlib | Configuration | `start_sample` | `num_samples` | Window duration |
| --- | --- | --- | ---: | ---: | ---: |
| E14 | v1.1.1 | [Default](E14_2026-06-20/config/E14_2026-06-20_saslib_v1.1.1.json) | 0 | 2000000 | 100 ms |
| E14 | v1.1.1 | [ION GNSS+](E14_2026-06-20/config/E14_2026-06-20_saslib_v1.1.1_ION2026.json) | 1030853 | 960000 | 48 ms |
| E18 | v1.1.1 | [Default](E18_2026-06-23/config/E18_2026-06-23_saslib_v1.1.1.json) | 0 | 2000000 | 100 ms |
| E18 | v1.1.1 | [ION GNSS+](E18_2026-06-23/config/E18_2026-06-23_saslib_v1.1.1_ION2026.json) | 848427 | 1140000 | 57 ms |
| September | v1.2.1 | [Default](PVT_2026-09-16/config/PVT_2026-09-16_saslib_v1.2.1.json) | 0 | 5000000 | 250 ms |

## Checking the results

- **Default configurations.** Compare the outputs with the JSON files in `expected_results/` and the PDFs without the `_ION2026` suffix in `figures/`.
- **June ION configurations.** Use the `*_ION2026.pdf` plots. The E1-B/E6-C peak comparisons use the selected windows, while the ECS plots show the full 100 ms. To locate an ECS peak in the distributed snapshot, add `start_sample` to `peak_index`.
- **September position.** The [correlation results](PVT_2026-09-16/expected_results/PVT_2026-09-16_saslib_v1.2.1_correlation.json) cover 13 satellites. The [reference position solution](PVT_2026-09-16/expected_results/PVT_2026-09-16_saslib_v1.2.1_position.json) uses the five authenticated satellites listed above (`satellites_used = 5`, `pvt_authenticated = true`).

The September reference run used the [IONEX file dated 14 September](PVT_2026-09-16/assistance_data/ionex/uqrg2570.26i) for E06, E21, E23 and E36. The supplied BGD corrections were disabled in that run.

## Related publications

R. Terris-Gallego et al., “[Validating Galileo SAS Range Authentication and Positioning with Live Signal-in-Space](https://doi.org/10.33012/2026.20740),” ION GNSS+ 2026, Orlando, FL, USA, pp. 2863–2877.

## License and attribution

The dataset, including the RECS containers, is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Third-party materials retain their original terms. See [LICENSE.txt](LICENSE.txt) for details.

Attribution: SPCOMNAV research group, Universitat Autònoma de Barcelona (UAB).
