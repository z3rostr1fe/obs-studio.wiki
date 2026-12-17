## Introduction

This fork is currently being used as a personal patched version of **OBS Studio** that will work for the **ROG Xbox Ally X**.

## Binary Releases

This fork requires building from source. No binary releases will be provided.

## Branches

| Branch | Description | Usage | Update Cadence |
| --- | --- | --- | --- |
| [master](https://github.com/z3rostr1fe/obs-studio/tree/master) | A mirror copy of the obs-studio/master branch. | For tracking. | When development calls for it. |
| [develop](https://github.com/z3rostr1fe/obs-studio/tree/develop) | The patched version of obs-studio/master branch. | For testing. | When development calls for it. |
| [stable](https://github.com/z3rostr1fe/obs-studio/tree/stable) | The patched version of obs-studio/release branch. | For daily use. | Regular cadence with obs-studio/release updates. |

## Patches

| Branch | Description |
| --- | --- |
| [feature/rtmp-hqcbr-support](https://github.com/z3rostr1fe/obs-studio/tree/feature/rtmp-hqcbr-support) | RTMP/RTMP clamps rate control to only use CBR. However, AMD AMF offers HQCBR. This patch addresses that, and potentially future CBR-family rate controls. |
| [feature/ui-rtmp-cbr-warning](https://github.com/z3rostr1fe/obs-studio/tree/feature/ui-rtmp-cbr-warning) | To ensure that the user is aware of the current implementation for RTMP services, a warning is added in the "Service Recommendations" regarding CBR-only being enforced by RTMP/RTMP streaming. |
| [feature/amd-hw-rc-preanalysis-compliance](https://github.com/z3rostr1fe/obs-studio/tree/feature/amd-hw-rc-preanalysis-compliance) | Pre-Analysis is always enabled for HQCBR, HQVBR, and QVBR. This patch makes it visible in the UI, and locks it in. |

## External Patches

| Branch | Commit |
| --- | --- |
| [Shakes4cc:fix/amd-av1-cbr-filler-data](https://github.com/Shakes4cc/obs-studio/tree/fix/amd-av1-cbr-filler-data) | obs-ffmpeg: Fix AMD AV1 CBR filler data bug |
