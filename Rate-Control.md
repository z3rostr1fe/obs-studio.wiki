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
- Test Video: [CS2 Announcement YouTube Video](https://www.youtube.com/watch?v=nSE38xjMLqE)
- [FFMetrics](https://github.com/fifonik/FFMetrics) v1.9 with [FFmpeg](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) v8.1 static binary.

### Reference Configuration

- Encoder: AMD HW H.264 (AVC)
- Rate Control: CQP
- CQ Level: 1
- Keyframe Interval: 0 (Auto)
- Preset: Quality
- Profile: high
- PreAnalysis: Off

### Output Configuration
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

### Steps

1. Convert the reference video (dynamic scene) using FFmpeg, with the necessary toggles for PreAnalysis and Pre-Encode.
2. Process the resulting video in FFMetrics.

## Findings

### FFMetric Results

| Rate Control | PreAnalysis | Rate Control PreEncode | PSNR | SSIM | VMAF | XPSNR |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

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

## Other Notes

- In FFmpeg, when using HQCBR, HQVBR, and QVBR rate controls without *-preanalysis* enabled, it forces an error. Compared to OBS Studio, where there is no error when using those rate controls when PreAnalysis is disabled in the encoder settings.

## Next Steps

- Further testing and validation necessary.