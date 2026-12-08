# HDMI vs DisplayPort

![License](https://img.shields.io/github/license/svetlyobg/HDMIvsDP)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/HDMIvsDP)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/HDMIvsDP)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/HDMIvsDP)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/HDMIvsDP)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/HDMIvsDP)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Сравнителни таблици на версиите на HDMI и DisplayPort (DP): максимална честота на опресняване за всяка резолюция, пропускателна способност и типични сценарии на употреба.

**Легенда:** ✅ поддържа · ❌ не поддържа · `-` няма данни

### HDMI

Версия | 720p | 1080p | 1440p | 2160p (4K) | 4320p (8K) | Скорост (Gbps) | 1 FHD монитор | Няколко FHD | 1 4K монитор | Няколко 4K | DVD/Blu-Ray | Кабелен интернет | 8K
-------|------|-------|-------|------------|------------|----------------|-|-|-|-|-|-|-
1.0 | 120 Hz | 60 Hz | 30 Hz | ❌ | ❌ | 4.95 |-|-|-|-|-|-|-
1.1 | 120 Hz | 60 Hz | 30 Hz | ❌ | ❌ | 4.95 |-|-|-|-|-|-|-
1.2 | 120 Hz | 60 Hz | 30 Hz | ❌ | ❌ | 4.95 |-|-|-|-|-|-|-
1.3 | 240 Hz | 120 Hz | 60 Hz | 30 Hz | ❌ | 10.2 |-|-|-|-|-|-|-
1.4 | 240 Hz | 120 Hz | 60 Hz | 30 Hz | ❌ | 10.2 |✅|❌|✅|❌|✅|✅|❌
2.0 | 480 Hz | 240 Hz | 144 Hz | 60 Hz | ❌ | 18.0 |✅|✅|✅|❌|✅|✅|❌
2.1 | 1560 Hz | 720 Hz | 360 Hz | 120 Hz | 60 Hz | 48.0 |✅|✅|✅|✅|✅|✅|✅ (60 Hz)

### DisplayPort

Версия | 720p | 1080p | 1440p | 2160p (4K) | 4320p (8K) | Скорост (Gbps) | 1 FHD монитор | Няколко FHD | 1 4K монитор | Няколко 4K | DVD/Blu-Ray | Кабелен интернет | 8K
-------|------|-------|-------|------------|------------|----------------|-|-|-|-|-|-|-
1.0 | 240 Hz | 144 Hz | 75 Hz | 30 Hz | ❌ | 10.8 |-|-|-|-|-|-|-
1.1 | 240 Hz | 144 Hz | 75 Hz | 30 Hz | ❌ | 10.8 |-|-|-|-|-|-|-
1.2 | 600 Hz | 240 Hz | 144 Hz | 60 Hz | ❌ | 21.6 |✅|✅|✅|✅|❌|❌|❌
1.3 | 1080 Hz | 480 Hz | 240 Hz | 120 Hz | 30 Hz | 32.4 |✅|✅|✅|✅|❌|❌|❌
1.4 | 1080 Hz | 480 Hz | 240 Hz | 120 Hz | 60 Hz | 32.4 |✅|✅|✅|✅|❌|❌|✅ (60 Hz)
2.0 | 2680 Hz | 1200 Hz | 600 Hz | 240 Hz | 60 Hz | 80.0 |✅|✅|✅|✅|❌|❌|✅ (120 Hz)

### Бележки

- Скоростите са сурови (raw) стойности на линка. Ефективната скорост след кодирането е по-ниска (напр. DP 1.0-1.1: 8.64 Gbps, DP 2.0: ~77.4 Gbps).
- 8K при HDMI 2.1 (60 Hz) и DP 1.4 (60 Hz), както и 8K 120 Hz при DP 2.0, изискват DSC (Display Stream Compression) или намалена цветова дискретизация (4:2:0).
- Най-високите честоти за ниски резолюции (напр. 720p/1080p при HDMI 2.1 и DP 2.0) са теоретични изчисления според пропускателната способност, а не режими от спецификациите.
- Източници: [HDMI Forum](https://www.hdmi.org/spec/hdmi2), [VESA DisplayPort 1.4](https://vesa.org/featured-articles/vesa-publishes-displayport-standard-version-1-4/).

### Лиценз

[MIT](LICENSE)

---

## English

Comparison tables of HDMI and DisplayPort (DP) versions: maximum refresh rate per resolution, bandwidth and typical use cases.

**Legend:** ✅ supported · ❌ not supported · `-` no data

### HDMI

Version | 720p | 1080p | 1440p | 2160p (4K) | 4320p (8K) | Bitrate (Gbps) | 1x FHD monitor | Multi FHD | 1x 4K monitor | Multi 4K | DVD/Blu-Ray | Wired Internet | 8K
--------|------|-------|-------|------------|------------|----------------|-|-|-|-|-|-|-
1.0 | 120 Hz | 60 Hz | 30 Hz | ❌ | ❌ | 4.95 |-|-|-|-|-|-|-
1.1 | 120 Hz | 60 Hz | 30 Hz | ❌ | ❌ | 4.95 |-|-|-|-|-|-|-
1.2 | 120 Hz | 60 Hz | 30 Hz | ❌ | ❌ | 4.95 |-|-|-|-|-|-|-
1.3 | 240 Hz | 120 Hz | 60 Hz | 30 Hz | ❌ | 10.2 |-|-|-|-|-|-|-
1.4 | 240 Hz | 120 Hz | 60 Hz | 30 Hz | ❌ | 10.2 |✅|❌|✅|❌|✅|✅|❌
2.0 | 480 Hz | 240 Hz | 144 Hz | 60 Hz | ❌ | 18.0 |✅|✅|✅|❌|✅|✅|❌
2.1 | 1560 Hz | 720 Hz | 360 Hz | 120 Hz | 60 Hz | 48.0 |✅|✅|✅|✅|✅|✅|✅ (60 Hz)

### DisplayPort

Version | 720p | 1080p | 1440p | 2160p (4K) | 4320p (8K) | Bitrate (Gbps) | 1x FHD monitor | Multi FHD | 1x 4K monitor | Multi 4K | DVD/Blu-Ray | Wired Internet | 8K
--------|------|-------|-------|------------|------------|----------------|-|-|-|-|-|-|-
1.0 | 240 Hz | 144 Hz | 75 Hz | 30 Hz | ❌ | 10.8 |-|-|-|-|-|-|-
1.1 | 240 Hz | 144 Hz | 75 Hz | 30 Hz | ❌ | 10.8 |-|-|-|-|-|-|-
1.2 | 600 Hz | 240 Hz | 144 Hz | 60 Hz | ❌ | 21.6 |✅|✅|✅|✅|❌|❌|❌
1.3 | 1080 Hz | 480 Hz | 240 Hz | 120 Hz | 30 Hz | 32.4 |✅|✅|✅|✅|❌|❌|❌
1.4 | 1080 Hz | 480 Hz | 240 Hz | 120 Hz | 60 Hz | 32.4 |✅|✅|✅|✅|❌|❌|✅ (60 Hz)
2.0 | 2680 Hz | 1200 Hz | 600 Hz | 240 Hz | 60 Hz | 80.0 |✅|✅|✅|✅|❌|❌|✅ (120 Hz)

### Notes

- Bitrates are raw link rates. Effective throughput after encoding is lower (e.g. DP 1.0-1.1: 8.64 Gbps, DP 2.0: ~77.4 Gbps).
- 8K on HDMI 2.1 (60 Hz) and DP 1.4 (60 Hz), and 8K 120 Hz on DP 2.0, require DSC (Display Stream Compression) or reduced chroma subsampling (4:2:0).
- The highest refresh rates at low resolutions (e.g. 720p/1080p on HDMI 2.1 and DP 2.0) are theoretical bandwidth calculations, not modes listed in the specifications.
- Sources: [HDMI Forum](https://www.hdmi.org/spec/hdmi2), [VESA DisplayPort 1.4](https://vesa.org/featured-articles/vesa-publishes-displayport-standard-version-1-4/).

### License

[MIT](LICENSE)
