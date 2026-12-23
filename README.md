# Chest-Mount RTK Pedestrian Navigation Dataset

A pedestrian inertial dataset recorded with a low-cost unit worn on the chest. One geo-referenced (WGS84) reference
trajectory follows the wearer from open sky through building entrances and over floor changes, and its accuracy is
measured on the recorded routes. A navigation system trained on the data, ChestNav, runs in real time on the
microcontroller of the unit.

**Website:** https://chestmountdataset.github.io/

> **Status.** Version 1.0 is in preparation together with the paper. The figures below describe that version and may
> still change. The files available today are the early release 0.1 (see [Download](#download)).

## At a glance

| | |
|---|---|
| Recordings | 147, from 14 units |
| Ground-truth time | 36.3 h, on 61 days between October 2025 and December 2026 |
| Recorded distance | 127 km (median recording 12 min, 0.67 km) |
| Outdoor | 116 recordings, 26.5 h, 92.9 km |
| Indoor and mixed | 31 recordings, 9.8 h, 34.3 km |
| Buildings | 4 at 3 sites, 2 to 8 floors per walk |
| Door crossings | 94 (51 entries, 43 exits) |
| Floor changes | 143, by stairs and elevators |
| Labelled subsets | backward walking, sidestepping, unit rotated by 90° or 180°, walks recorded by 2 or 3 units at once |

Hours and distance are summed over the recordings. On 18 walks two or three units recorded the same route at the same
time (42 recordings), so the recorded distance is not the distance walked.

## The device

<img src="assets/img/rig_worn_crop.jpg" alt="The chest mount as worn: reference receiver with two GNSS antennas, unit clipped above it" width="360"> <img src="assets/img/rig_table.jpg" alt="Front view of the chest mount on a table" width="360">

The unit is a KTag: a tag built around an ESP32-S3 microcontroller and worn on the chest. All 14 units carry the same
inertial, magnetic and pressure sensors. Its GNSS receiver is a u-blox NEO-F10N. The units that record the outdoor
reference carry a u-blox ZED-F9P RTK module in its place; they only collect data, and ChestNav runs on units with the
NEO-F10N. On walks that enter buildings the unit is clipped above the Vision-RTK 2 reference on one chest mount
(photos).

## What is in a recording

| Stream | Source | Rate |
|---|---|---|
| Acceleration, angular rate | Bosch BHI360 | 100 Hz (200 Hz in 18 recordings) |
| Magnetic field | Bosch BMM350 | 30 to 50 Hz |
| Pressure | Bosch BMP581 | 12.5 Hz |
| Consumer GNSS | u-blox NEO-F10N of the unit; for units with the RTK module, a phone carried by the wearer | 1 Hz |
| Attitude and steps | firmware of the unit (ESP32-S3) | 100 Hz, per step |
| Reference, outdoor | u-blox ZED-F9P (RTK), antenna on a chest unit | 1 Hz |
| Reference, indoor | Fixposition Vision-RTK 2, on the same chest mount as the unit | logged by the unit |

The consumer GNSS is a recorded stream and never part of the ground truth. 133 of the 147 recordings have it: 99 from
a phone and 34 from the unit.

### File format

A recording is one CSV file written by the unit. Each row has a `type` and a time stamp `time(ms)` (UTC milliseconds);
only the columns of that type are filled.

| `type` | Rate | Columns |
|---|---|---|
| `pdr` | 100 Hz | `ax ay az (G)`, `gx gy gz (rps)`, `mx my mz (uT)`, `yaw pitch roll (rad)`, `stride (m)`, `gBiasx gBiasy gBiasz (rps)` |
| `pressure` | 12.5 Hz | `pressure (hPa)`, `temperature (C)` |
| `gnss` | 1 Hz | `lat long (deg)`, `alt (m)`, `vel_north vel_east vel_down (m/s)`, `pdop`, `hor_acc ver_acc (m)`, `sat_used`, and on RTK units `rtk_status` (0 no fix, 1 float, 2 fixed) |
| `vrtk2` | indoor and mixed walks | `pos_x pos_y pos_z (m, ECEF)`, `lat long alt`, orientation quaternion, `fusion_status`, `gnss1_fix gnss2_fix` |

Acceleration is in units of g (about 1.0 at rest), angular rate in rad/s. Version 1.0 adds, per recording, the
ground-truth trajectory with its per-sample flag, the synchronisation parameters, and one table with unit, day, walk,
motion, mount and role of every recording.

## Ground truth

**Outdoors** the reference is built from fixed RTK epochs alone. Every sample carries a flag for the gap it lies in:

| Flag | Gap to the nearest fix | Method |
|---|---|---|
| F | within 2.5 s | spline through the fixes |
| S | 2.5 to 5 s | interpolation with the RTK velocities |
| E | 5 to 30 s | smoothed filter that uses the steps of the unit; marked, and not used for scoring |
| X | longer | not bridged |

**Indoors** the reference is the position of the receiver on the chest mount: an RTK fix under open sky, then visual-inertial
odometry inside, in the same frame. Valid labels cover 90.2% of the outdoor and 99.4% of the indoor reference time.

### Measured accuracy

| Quantity | Measured by | Sample | Result |
|---|---|---|---|
| Static noise, horizontal / vertical | scatter while standing still | 22 periods, 15 recordings | 0.9 / 0.9 cm |
| Height repeatability | revisits closer than 0.5 m | 614 pairs, 33 recordings | 3.6 cm median |
| Bridged RTK gap of 10 / 30 / 60 s | masked RTK, smoothed filter | 42 recordings | 13 / 28 / 53 cm (90th percentile 0.41 / 0.90 / 1.5 m) |
| Same gaps, linear interpolation | | | 0.28 / 1.6 / 4.7 m |
| Offset of the indoor reference to the IMU | cross-correlation, 95% bound | 18 recordings | 21 ms median, 54 ms max |
| Delay of the GNSS time stamps of the unit | GPS time of the reference | 20 recordings | 155 ms (s.d. 6.7 ms) |
| Indoor: passage of stairs and elevators | distance to the mapped shaft | 109 floor changes, 23 recordings | 0.8 m median (90th percentile 2.5 m) |
| Indoor: points marked on the floor plan | mean error, one rigid alignment per run | 51 and 55 points, 2 runs | 1.05 and 0.80 m |
| Indoor: height against the nominal floor level | points on the other floors, median | 42 and 46 points | 0.60 and 0.11 m |
| Indoor reference without GNSS against RTK | antennas disabled, outdoors (worst case) | 1 run | 1.8 / 3.5 / 6.6 m after 100 / 200 / 300 m |

The indoor figures are preliminary upper bounds from two runs in one building. Read the indoor ground truth as accurate
to about 1 to 2 m and degrading with the distance since the last RTK fix.

### Against a phone tracker

In the two indoor runs a phone running ARCore was rigidly attached to the reference, and both were compared at the
marked points (mean error, preliminary).

| Alignment to the plan | Reference | ARCore |
|---|---:|---:|
| Separately on every stair-free segment | 0.84 and 0.66 m | 1.19 and 0.76 m |
| Once per run | 1.05 and 0.80 m | 29.5 and 30.7 m |

Within a segment without stairs the two are equivalent. Over a whole run the phone tracker loses its heading in the
stairwells, while the reference keeps one frame. Without GNSS the reference is no better than the phone tracker:
outdoors with its antennas disabled it is 1.8, 3.5 and 6.6 m off after 100, 200 and 300 m, against 1.8, 1.2 and 3.3 m
for ARCore.

## Splits

| | Recordings | Hours | km |
|---|---:|---:|---:|
| Test (five-fold cross-validation) | 69 | 15.9 | 57.1 |
| Test, not scored | 7 | 1.9 | 3.4 |
| Training only | 71 | 18.5 | 66.7 |

Folds are grouped over collection days and multi-unit walks, so a route walked on one day is never in training and test
at once. Who wore the unit was not recorded per recording, so there is no split by person.

## Benchmark

Five-fold cross-validation over all 69 test recordings, every kind of motion together: 63 with normal walking, 4 with
backward walking and 2 with sidestepping. Errors are computed in the geo-referenced frame, without aligning the estimate
to the ground truth.

| Velocity source | Parameters | Velocity RMSE, outdoor / indoor (m/s) | Drift after 5 min, GT heading (m) | ATE / RTE, heading of the unit (m) | ATE / RTE, GT heading (m) |
|---|---:|---:|---:|---:|---:|
| SR16, int8 (runs on the unit) | 67 k | 0.073 / 0.089 | 3.5 | 30.4 / 11.3 | 4.84 / 1.60 |
| TCN40, int8 | 51 k | 0.072 / 0.087 | 3.1 | 30.5 / 11.3 | 4.76 / 1.55 |
| RoNIN ResNet-18, retrained | 4.6 M | 0.070 / 0.083 | 4.2 | 30.2 / 11.2 | 4.79 / 1.55 |
| RoNIN LSTM, retrained | 217 k | 0.106 / 0.113 | 3.7 | 31.0 / 11.4 | 4.45 / 1.54 |
| RoNIN TCN, retrained | 540 k | 0.088 / 0.105 | 3.5 | 30.6 / 11.2 | 4.13 / 1.38 |
| TLIO-style, retrained | 5.0 M | 0.101 / 0.131 | 5.2 | 30.9 / 11.3 | 6.17 / 1.98 |
| RoNIN ResNet-18, published weights | 4.6 M | 0.237 / 0.218 | 13.1 | 34.2 / 12.9 | 13.3 / 5.06 |
| Step-based dead reckoning of the unit | n/a | 0.142 / 0.190 | 6.7 | 38.9 / 14.2 (66 recordings) | 17.2 / 5.99 |

The step-based row has 66 recordings: the unit counted too few steps in two normal and one sidestepping recording. Drift
is the median over the 49 recordings in which every source reaches the 5-minute mark. ATE and RTE follow the definition
of the RoNIN code (RTE over 60 s), as the mean over recordings; RMSE is the median over recordings. Seven further
recordings of the test walks, from units whose heading drifted by more than 7 deg/min, are predicted but not scored.

On the backward and sidestepping walks alone, the step-based dead reckoning is 253 and 76 m off after five minutes and
the retrained networks 5 to 15 m (SR16: 12 and 9 m), against 3 to 5 m in normal walking (ground-truth heading). Recordings with a rotated
unit are training-only and not part of the table.

## ChestNav: navigation on the chest unit

ChestNav tracks the wearer from outdoors into a building and over its floors, in real time on the microcontroller of the
unit, without infrastructure in the building and without action of the wearer at the entry.

1. **Velocity.** A causal streaming 1-D ResNet with 67 k parameters, quantised to int8, gives a forward and a lateral
   velocity every 0.2 s from the IMU in a gravity-aligned frame.
2. **Outdoors.** A Kalman filter estimates the offset between the yaw of the unit and the course of consumer GNSS; a
   second one tracks the position.
3. **Building entry.** When no good fix has arrived for 20 s and the track has passed within 15 m of a mapped entrance,
   it is anchored there: start position, building and floor.
4. **Indoors.** A filter with 500 particles propagates with the network velocity on the walkable area of the floor; the
   barometer selects the floor.
5. **Map.** Walkable grid per floor and entrances from an indoor map tool, registered to the reference.

Cost on the ESP32-S3 (160 MHz): network step 7.6 ms, particle-filter step 5.0 ms, one output about 22 ms of a 200 ms
cycle, model 72 kB.

Position error after 16 building entries (10 test recordings, two buildings), replayed offline in the configuration of
the unit and counted from the last good GNSS fix:

| | after 1 min | after 2 min | after 5 min |
|---|---:|---:|---:|
| Dead reckoning, median | 3.9 m | 5.4 m | 12.8 m |
| Entrance snap and map filter, median | 2.2 m | 2.5 m | 5.8 m |
| 90th percentile | 5.0 m | 8.6 m | 14.1 m |
| Better than dead reckoning, of 16 | 13 | 12 | 12 |

A small sample: seven of the 16 entries come from two recordings, and after a correction for the three time marks only
the first difference is significant at 0.01. The numbers are not compared with those of other systems, whose routes,
references and error definitions differ.

## Limitations and known issues

- **One placement, one device family.** Chest only. Nothing transfers to other placements without new data.
- **Wearers.** Not recorded per recording. Two units recorded 82 of the 116 outdoor recordings.
- **Indoor ground truth.** Metre level, checked in one building against points marked by hand.
- **Outdoor gaps.** Flag-E samples depend on the steps of the unit and are not scored.
- **Gyroscope range.** ±125 °/s; fast body turns saturate it, about 15 times per hour of normal walking.
- **IMU time stamps.** Up to 2.9% of the sample intervals are stretched to 12 to 15 ms and compressed in the next batch;
  no sample is lost.
- **Magnetometer.** On the two units that recorded most outdoor data the magnetic heading is off by 44 to 54°.
- **GNSS time stamps.** Their delay (155 ms) was measured on one type of unit and is assumed for the other.
- **Metric conversion.** The outdoor labels convert latitude and longitude to metres with one constant for both axes:
  distances are 0.32% too long northwards and 0.12% too short eastwards. Indoor labels are not affected.
- **Motion.** No running in the recordings.
- **Consumer GNSS.** 14 of the 147 recordings have none.

## Download

| Version | Content | Status | Link |
|---|---|---|---|
| **1.0** | The dataset described above: 147 recordings, raw streams, ground truth with quality flags, building maps, roles and folds | in preparation, released with the paper | to be announced |
| 0.1 (July 2026) | Early outdoor release: 113 sessions as HDF5 with JSON metadata, local east-north-up frame per session. Its ground truth fused RTK with step-based dead reckoning; version 1.0 replaces it with a reference that does not use the IMU | available, superseded | [Google Drive folder](https://drive.google.com/drive/folders/1Awp0DR8nec4EEV6K0EZ6NuNFcNc8CS4G?usp=drive_link) |

**Licence.** To be stated with version 1.0. Until then, please ask before redistributing the data.

**Code.** Reading and scoring scripts, the five folds and the baselines are released with version 1.0.

**Privacy.** The recordings hold sensor streams only: no images, no audio, no names. The reference trajectories are
geo-referenced, so the data show where each walk took place.

## Citation

The paper that describes the dataset is in preparation. Until it is published, please cite this page:

```bibtex
@misc{chestmount_rtk_dataset,
  title        = {Chest-Mount {RTK} Pedestrian Navigation Dataset},
  howpublished = {\url{https://github.com/chestmountdataset/chestmountdataset.github.io}},
  year         = {2026},
  note         = {Version 1.0 in preparation}
}
```

## Related publications

- The unit and a cloud-based system on it: "A Device–Cloud Split Fusion Architecture for Seamless Indoor–Outdoor
  Wearable Pedestrian Positioning Over Bandwidth-Constrained Links", IEEE Transactions on Instrumentation and
  Measurement, 2026, [doi:10.1109/TIM.2026.3761234](https://doi.org/10.1109/TIM.2026.3761234).
- The step-based dead reckoning of the firmware: "Real-time Pedestrian Dead Reckoning For IoT Based
  Platform-Independent Positioning System", IEEE SMC 2024,
  [doi:10.1109/SMC54092.2024.10831327](https://doi.org/10.1109/SMC54092.2024.10831327).
- An edge-device system with the same tag: "Edge-Centric Indoor-Outdoor Positioning Using LoRa Communication For
  Emergency Response", IPIN 2026, [doi:10.1109/IPIN72673.2026.11772545](https://doi.org/10.1109/IPIN72673.2026.11772545).
- The indoor map tool: "A Framework for Indoor Map Layout Construction in Collaborative Positioning: Optimized Analysis
  of Reachability and Vertical Transitions", IEEE SMC 2025,
  [doi:10.1109/SMC58881.2025.11343596](https://doi.org/10.1109/SMC58881.2025.11343596).

## Contact

Questions, problems with the data and corrections: please open an [issue](https://github.com/chestmountdataset/chestmountdataset.github.io/issues).

## Changelog

- **23 Dec 2026.** Photos of the chest mount, receiver models, comparison of the reference with a phone tracker, and a
  section on ChestNav. Website moved to chestmountdataset.github.io.
- **Dec 2026.** Page and README rewritten for version 1.0 (in preparation): indoor and mixed walks, measured ground-truth
  accuracy, benchmark. Website added.
- **Jul 2026.** Version 0.1: 113 outdoor sessions.

## This repository

The website is static: `index.html`, `assets/` (style, script, data for the figures). No build step. To view it locally:

```bash
python3 -m http.server 8000
```
