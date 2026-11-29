## Premise

In the AMF specification, HQCBR, HQVBR, and QVBR rate controls required PreAnalysis to be enabled. The AMF specification also advised that these rate controls "target improving subjective quality with the possible loss of objective quality (PSNR SSIM or VMAF)", so objective quality is expected to go down.

However, there is also the rate-controlled preanalysis called PreEncode. In addition, OBS Studio does not currently enforce PreEncode in HEVC and AV1. The mechanisms on how these interact needs to be documented.

## Objective

To determine the impacts of PreAnalysis and Rate Control PreEncode in encoder rate controls, specifically HQCBR, HQVBR, and QVBR.

## Methodology

### Environment
- CPU: AMD Ryzen AI Z2 Extreme
- GPU: AMD Radeon(TM) 890M Graphics
- Windows Version: 10.0 Build 26300 (release: 26H2; revision: 10075; 64-bit)
- OBS Studio 33.0.3 (Patched with AV1 CBR Fix)
- Test Video: [CS2 Announcement YouTube Video](https://www.youtube.com/watch?v=nSE38xjMLqE)
- [FFMetrics](https://github.com/fifonik/FFMetrics) with [FFmpeg](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) 8.1 static binary.

### Reference Configuration

- Encoder: AMD HW H.264 (AVC)
- Bitrate: 6000 Kbps
- Keyframe Interval: 0 (Auto)
- Preset: Quality
- Profile: high
- PreAnalysis: Off

### Steps

1. Put a static scene in Program.
2. Setup Preview with the test video, which should reset playback to start when it goes into Program.
3. Set the Tools > Output Timer to record 1 minute 10 seconds.
4. Press Start in the Output Timer for recording, and wait 10 seconds.
5. Switch the Program to the test video.
6. Process the resulting video in FFMetrics.

## Findings

### Encoder: AMD HW AV1 Results (Best to Worst)

| Rate Control | PreAnalysis | Rate Control PreEncode | PSNR | SSIM | XPSNR |
| --- | --- | --- | --- | --- | --- |
| HQCBR | Yes | No | 26.3879 | 0.9279 | 26.9270 |
| VBR | No | No | 24.4332 | 0.9026 | 25.2102 |
| HQVBR | Yes | Yes | 22.0288 | 0.8666 | 23.7048 |
| HQCBR | Yes | Yes | 21.3312 | 0.8568 | 22.4461 |
| CBR | No | No | 19.8743 | 0.8354 | 20.0490 |
| HQVBR | No | No | 18.8795 | 0.8237 | 17.9116 |
| HQCBR | No | No | 19.9231 | 0.8405 | 19.5371 |
| HQVBR | No | Yes | 19.6308 | 0.8365 | 19.0687 |
| HQVBR | Yes | No | 19.2598 | 0.8251 | 18.9321 |
| HQCBR | No | Yes | 18.4649 | 0.8152 | 17.2701 |

### GPU Usage

- PreAnalysis Only: +2-3% GPU Usage
- Rate-Controlled PreEncode Only: +2-3% GPU Usage
- PreAnalysis+PreEncode Enabled: +5-6% GPU Usage

## Significance

1. Objective quality (PSNR/SSIM/XPSNR) confirmed to go down for HQCBR and HQVBR. The expectation is **subjective quality** is improved.
2. Rate-controlled Pre-Encode's only job is to make sure that the target bitrate is hit properly, with minimal overshoots. This results in a lower quality output.
3. The goal of PreAnalysis is to improve the quality of the encoded output. The results in using PreAnalysis may vary between CBR and VBR rate controls.
4. PreAnalysis and/or PreEncode requirements for HQCBR/HQVBR/QVBR may impact overall GPU performance. Hard-coding PreAnalysis and/or PreEncode is not advisable.
5. (At least) AMD HW AV1 not hard-coding the Pre-Encode to be applied in OBS Studio encoders may be due to the poor objective scores and/or performance impact.
6. Use of PreAnalysis and/or Pre-Encode is only advisable for GPU's that are powerful enough. Else, use rate controls as-is.

## Next Steps

- Further testing and validation necessary.