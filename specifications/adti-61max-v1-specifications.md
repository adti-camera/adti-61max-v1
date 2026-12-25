# ADTi 61MAX V1 specifications

[Documentation home](../README.md) ·
[Official product page](https://www.adti.camera/products/adti-61mp-61s-v1-surveyor-drone-mapping-cameras)

Sourced from the official ADTi product page. Anything not stated on
that page is marked as not specified; verify before integration.

| Item | Value |
| --- | --- |
| Sensor | Sony IMX455 back-illuminated CMOS |
| Effective megapixels | 61 |
| Sensor format / size | Full frame, 876 mm² (36.5 × 24 mm), 9576 × 6388 (as listed on page) |
| Pixel pitch | 4.4 µm × 4.4 µm (as listed on page) |
| Aspect ratio | 3:2 |
| Image resolution | 9576 × 6388 (61 MP, 3:2) |
| Image format | JPEG |
| Shutter | Lightweight inter-mirror mechanical, replaceable; 1/100–1/10000 s |
| Continuous shooting | 2.0 fps |
| Exposure interval | ≥0.5 s (recommended capture interval 1.0 s) |
| Video | 1920×1080 60p (28 Mbps); 640×480 30p (3 Mbps); MP4; HDMI out |
| Lens options | 21 mm fixed (FOV D92°/H81°/V60°, distortion <0.3%); 35 mm fixed (52 mm equivalent listed, FOV D57°/H48.6°/V33.4°, distortion <0.037%); 50 mm fixed (24.5 mm equivalent listed, FOV D42.2°/H35.6°/V24.3°, distortion <0.3%); manual fixed focus, non-interchangeable, f/5.6, 50 m–infinity |
| Size | 72 × 68 × 106 mm |
| Weight | 290 g with 21 mm lens; page lists 248 g for 40/56 mm lenses (lens options listed are 21/35/50 mm — verify) |
| Package | 145 × 100 × 60 mm, 800 g |
| Power | 12–28 V DC (LiPo or Li-ion) |
| Operating temperature | −10 to 40 °C |
| Trigger interface | Not specified on the official product page — confirm with ADTi |
| Geotagging | PPK hot-shoe output built in; direct Pixhawk geotagging requires separate ADTi POS&CTRL unit |
| SDK | SDK control protocol can be opened to users (details not specified on product page) |

## Notes / to confirm

- Weight line references 40/56 mm lenses while lens options are 21/35/50 mm; equivalent focal lengths also look inconsistent — verify.
- Trigger interface and QGroundControl camera-control support are not stated on the page; Camera Assistant 1.0.1 notes do not list 61MAX V1.
