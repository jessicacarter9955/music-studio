# music-studio

Independent repository for bounded CI tests and integration. No production service, credentials, user audio, or model weights in Git. Review source and weight licenses individually before commercial deployment.

## Upstream projects
- https://github.com/scragnog/HOT-Step-CPP

## Acceptance gates
1. Source checkout and exact commit recorded.
2. Install and CPU runtime initialization.
3. Genuine model inference with an original synthetic or consented input and validated audio output.
4. Wall time, peak RSS, disk usage and output duration recorded.
5. License reviewed separately. No success claim based solely on checkout or imports.
