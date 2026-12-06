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
- FFmpeg v8.1
- Dynamic Test Video: [CS2 Announcement YouTube Video](https://www.youtube.com/watch?v=nSE38xjMLqE)
- Static Reference: Test Card (from [ChaosLens](https://chaoslens.com/screen-testing-tools/display-test-card-generator/))
- [FFMetrics](https://github.com/fifonik/FFMetrics) v1.9 with [FFmpeg](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) v8.1 static binary and VMAF v0.6.1.

### Reference Configuration

- Encoder: AMD HW H.264 (AVC)
- Rate Control: CQP
- CQ Level: 1
- Keyframe Interval: 0 (Auto)
- Preset: Quality
- Profile: high
- PreAnalysis: Off

### Output Configuration (H.264)
- Encoder: FFmpeg 8.1
- Codec: h264_amf

#### HQCBR
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc hqcbr -b:v 6000k -preanalysis true -preencode false -filler_data true -enforce_hrd true -c:a copy h264_hqcbr-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc hqcbr -b:v 6000k -preanalysis true -preencode true -filler_data true -enforce_hrd true -c:a copy h264_hqcbr-pa+rcpe.mp4
````

#### CBR
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cbr -b:v 6000k -preanalysis false -preencode false -filler_data true -enforce_hrd true -c:a copy h264_cbr.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cbr -b:v 6000k -preanalysis true -preencode false -filler_data true -enforce_hrd true -c:a copy h264_cbr-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cbr -b:v 6000k -preanalysis true -preencode true -filler_data true -enforce_hrd true -c:a copy h264_cbr-pa+rcpe.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cbr -b:v 6000k -preanalysis false -preencode true -filler_data true -enforce_hrd true -c:a copy h264_cbr-rcpe.mp4
````

#### VBR
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_peak -b:v 6000k -preanalysis false -preencode false -enforce_hrd true -c:a copy h264_vbr.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_peak -b:v 6000k -preanalysis true -preencode false -enforce_hrd true -c:a copy h264_vbr-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_peak -b:v 6000k -preanalysis true -preencode true -enforce_hrd true -c:a copy h264_vbr-pa+rcpe.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_peak -b:v 6000k -preanalysis false -preencode true -enforce_hrd true -c:a copy h264_vbr-rcpe.mp4
````

#### HQVBR
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc hqvbr -b:v 6000k -preanalysis true -preencode false -enforce_hrd true -c:a copy h264_hqvbr-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc hqvbr -b:v 6000k -preanalysis true -preencode true -enforce_hrd true -c:a copy h264_hqvbr-pa+rcpe.mp4
````

#### VBR_LAT
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_latency -b:v 6000k -preanalysis false -preencode false -enforce_hrd true -c:a copy h264_vbrlat.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_latency -b:v 6000k -preanalysis true -preencode false -enforce_hrd true -c:a copy h264_vbrlat-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_latency -b:v 6000k -preanalysis true -preencode true -enforce_hrd true -c:a copy h264_vbrlat-pa+rcpe.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc vbr_latency -b:v 6000k -preanalysis false -preencode true -enforce_hrd true -c:a copy h264_vbrlat-rcpe.mp4
````

#### QVBR
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc qvbr -qvbr_quality_level 20 -preanalysis true -preencode false -c:a copy h264_qvbr-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc qvbr -qvbr_quality_level 20 -preanalysis true -preencode true -c:a copy h264_qvbr-pa+rcpe.mp4
````

#### CQP
````
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cqp -qp_i 20 -qp_p 20 -qp_b 20 -preanalysis false -preencode false -c:a copy h264_cqp.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cqp -qp_i 20 -qp_p 20 -qp_b 20 -preanalysis true -preencode false -c:a copy h264_cqp-pa.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cqp -qp_i 20 -qp_p 20 -qp_b 20 -preanalysis true -preencode true -c:a copy h264_cqp-pa+rcpe.mp4
ffmpeg -i .\Ref\H264_CQP1.mp4 -c:v h264_amf -rc cqp -qp_i 20 -qp_p 20 -qp_b 20 -preanalysis false -preencode true -c:a copy h264_cqp-rcpe.mp4
````

### Output Configuration (AV1)
- Encoder: AMD HW (via a modified OBS Studio version)
- Codec: AV1

**NOTE:** FFmpeg av1_amf was not used, because it also suffered the same "CBR behaving like VBR/CQP" behavior. As a result, only static reference will be used when encoding via OBS Studio.

**NOTE2:** Av1RateControlPreEncode and Av1EnablePreAnalysis were used in the AMF/FFmpeg Encoder Options. Pre-Analysis checkbox in the encoder was not used.

### Steps

1. Convert the reference video (dynamic scene), with the necessary toggles for PreAnalysis and Pre-Encode.
2. Process the resulting video in FFMetrics.

## Findings

### FFMetric Results (h264_amf - Dynamic)

| Rate Control | PreAnalysis | Rate Control PreEncode | PSNR | SSIM | VMAF | XPSNR |
| --- | --- | --- | --- | --- | --- | --- |
| CQP20 | Yes | No | **48.0361** | **0.9941** | **96.8763** | 44.2405 |
| CQP20 | Yes | Yes | **48.0361** | **0.9941** | **96.8763** | 44.2405 |
| CQP20 | No | Yes | 48.0174 | 0.9941 | 96.8373 | **44.2478** |
| CQP20 | No | No | 48.0174 | 0.9941 | 96.8373 | **44.2478** |
| VBR | Yes | No | 40.8452 | 0.9795 | 88.7889 | 40.3531 |
| VBR | Yes | Yes | 40.6935 | 0.9792 | 88.6220 | 40.2942 |
| VBR | No | Yes | 40.5322 | 0.9779 | 88.1598 | 40.1543 |
| CBR | Yes | No | 40.4073 | 0.9773 | 87.8641 | 40.0118 |
| CBR | Yes | Yes | 40.3834 | 0.9771 | 87.7510 | 39.9504 |
| VBR | No | No | 40.4708 | 0.9774 | 87.7467 | 40.0897 |
| CBR | No | Yes | 40.0133 | 0.9753 | 86.8116 | 39.6967 |
| VBR_LAT | Yes | No | 39.9294 | 0.9756 | 86.7854 | 39.5040 |
| VBR_LAT | Yes | Yes | 39.9696 | 0.9756 | 86.7605 | 39.3789 |
| CBR | No | No | 39.9123 | 0.9751 | 86.6791 | 39.6752 |
| VBR_LAT | No | No | 39.6437 | 0.9739 | 86.0111 | 39.2676 |
| VBR_LAT | No | Yes | 39.5539 | 0.9738 | 85.9772 | 39.1242 |
| HQVBR | Yes | No | 39.3390 | 0.9795 | 84.8054 | 38.9105 |
| HQVBR | Yes | Yes | 39.2339 | 0.9791 | 84.6144 | 38.8619 |
| HQCBR | Yes | No | 38.0533 | 0.9735 | 80.8402 | 37.8545 |
| HQCBR | Yes | Yes | ***37.9918*** | ***0.9731*** | 80.6918 | 37.8056 |
| QVBR | Yes | Yes | 38.6317 | 0.9766 | ***80.4267*** | ***36.8066*** |
| QVBR | Yes | No | 38.6317 | 0.9766 | ***80.4267*** | ***36.8066*** |

### FFMetric Results (AMD HW AV1 - Static)

| Rate Control | PreAnalysis | Rate Control PreEncode | PSNR | SSIM | VMAF | XPSNR |
| --- | --- | --- | --- | --- | --- | --- |
| CBR | Yes | No | 70.2755 | 1.0000 | **97.4377** | 66.9076 |
| CQP20 | Yes | No | 72.9876 | **1.0000** | 97.4375 | **70.2750** |
| CQP20 | Yes | Yes | **72.9876** | **1.0000** | 97.4375 | **70.2750** |
| CBR | No | Yes | 64.6509 | 0.9998 | 97.4358 | 61.3101 |
| CBR | Yes | Yes | 64.9904 | 0.9998 | 97.4333 | 61.6203 |
| CBR | No | No | 68.2317 | 0.9999 | 97.4260 | 65.4418 |
| VBR_LAT | Yes | No | 63.7129 | 0.9998 | 97.4240 | 63.0117 |
| VBR | Yes | Yes | 64.1471 | 0.9998 | 97.4229 | 67.2104 |
| VBR | Yes | No | 64.1434 | 0.9998 | 97.4228 | 67.2052 |
| VBR_LAT | Yes | Yes | 61.6391 | 0.9996 | 97.4223 | 59.2091 |
| VBR_LAT | No | Yes | 61.2737 | 0.9996 | 97.4190 | 58.8760 |
| VBR | No | Yes | 63.2078 | 0.9998 | 97.4165 | 65.0061 |
| VBR | No | No | 63.2051 | 0.9998 | 97.4165 | 65.0026 |
| VBR_LAT | No | No | 63.0682 | 0.9998 | 97.4086 | 63.0353 |
| CQP20 | No | Yes | 53.0739 | 0.9980 | 97.1826 | 50.1235 |
| CQP20 | No | No | 53.0739 | 0.9980 | 97.1826 | 50.1235 |
| HQCBR | Yes | No | 54.3025 | 0.9985 | 97.1753 | 52.7643 |
| HQCBR | Yes | Yes | 54.3025 | 0.9985 | 97.1753 | 52.7643 |
| HQVBR | Yes | No | 54.3025 | 0.9985 | 97.1753 | 52.7642 |
| HQVBR | Yes | Yes | 54.3025 | 0.9985 | 97.1753 | 52.7642 |
| QVBR | Yes | Yes | ***48.8055*** | ***0.9960*** | ***96.4376*** | ***47.0122*** |
| QVBR | Yes | No | ***48.8055*** | ***0.9960*** | ***96.4376*** | ***47.0122*** |

### GPU Usage

- PreAnalysis Only: +2-3% GPU Usage
- Rate-Controlled PreEncode Only: +2-3% GPU Usage
- PreAnalysis+PreEncode Enabled: +5-6% GPU Usage

## Significance

1. Objective quality (PSNR/SSIM/VMAF/XPSNR) confirmed to go down for QVBR, HQCBR and HQVBR. The expectation is **subjective quality** is improved.
2. Rate-controlled Pre-Encode's only job in CBR, VBR, and VBR_LAT is to make sure that the target bitrate is hit properly, with minimal overshoots. This results in a lower objective scores that may or may not necessarily fail subjective ratings.
3. The goal of PreAnalysis is to improve the quality of the encoded output. Whenever it is enabled, it elevates the objective scores.
4. PreAnalysis requirements for HQCBR/HQVBR/QVBR has an impact to overall GPU performance. Enabling Pre-Encode with it further impacts overall GPU performance.
5. AMD HW AV1 not enabling the Pre-Encode property in OBS Studio by default may be due to the resulting poor objective scores and/or performance impact.
6. Use of PreAnalysis and/or Pre-Encode is only advisable for GPU's that are powerful enough. Else, use rate controls as-is.

## Other Notes

- In FFmpeg, when using HQCBR, HQVBR, and QVBR rate controls without *-preanalysis* enabled, it forces an error.
- OBS Studio is confirmed to error out on QVBR, HQVBR, and HQCBR when Av1EnablePreAnalysis is explicitly set to "false". The default is set within the driver itself, because PreAnalysis isn't explicitly declared as enabled by default in the source code.
- AV1 CQ levels use a range of 1-255 (mapped as 1-63 within OBS Studio CQ Levels), rather than 1-51. AV1 results will be slightly different from other codecs.
- In the h264_amf encoder of FFmpeg v8.1, HQCBR and HQVBR were affected by the Av1RateControlPreEncode setting enabled, for some reason. Pre-Encode, by design, was only supposed to be applied in CBR, VBR, and VBR_LAT.

## Next Steps

- Further testing and validation can be conducted in future studies regarding dynamic content on AV1 encoding.