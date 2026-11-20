## Introduction

This fork is currently being used as a personal patched version of **OBS Studio** that will work for the **ROG Xbox Ally X**.

## Branches

| Branch | Description | Update Cadence |
| --- | --- | --- |
| master | A mirror copy of the obs-studio/master branch. Used for tracking. | When development calls for it. |
| develop | The patched version of obs-studio/master branch. | When development calls for it. |
| stable | The patched version of obs-studio/release branch. | Regular cadence with obs-studio/release updates. |

## Patches

| Branch | Description |
| --- | --- |
| feature/rtmp-hqcbr-support | RTMP/RTMP clamps rate control to only use CBR. However, AMD AMF offers HQCBR. This patch addresses that, and potentially future CBR-family rate controls. |
| feature/ui-rtmp-cbr-warning | To ensure that the user is aware of the current implementation for RTMP services, a note is added in the "Service Recommendations" regarding CBR-only being enforced by RTMP/RTMP streaming. |

## External Patches

| Branch | Commit |
| --- | --- |
| Shakes4cc:fix/amd-av1-cbr-filler-data | obs-ffmpeg: Fix AMD AV1 CBR filler data bug |