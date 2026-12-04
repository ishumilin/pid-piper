<div align="center">
  <img alt="Swiss Made Software" src="https://img.shields.io/badge/Swiss_Made_Software-white?logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzMiAzMiI%2BPHJlY3Qgd2lkdGg9IjMyIiBoZWlnaHQ9IjMyIiBmaWxsPSIjRDUyQjFFIi8%2BPHJlY3QgeD0iMTMiIHk9IjYiIHdpZHRoPSI2IiBoZWlnaHQ9IjIwIiBmaWxsPSIjRkZGIi8%2BPHJlY3QgeD0iNiIgeT0iMTMiIHdpZHRoPSIyMCIgaGVpZ2h0PSI2IiBmaWxsPSIjRkZGIi8%2BPC9zdmc%2B">
  <img alt="nDSG & GDPR Compliant" src="https://img.shields.io/badge/Privacy-nDSG_%26_GDPR_Compliant-brightgreen">
</div>
<br>
<br>
<div align="center">
  <img src="https://www.pid-piper.shumil.in/icon.png" alt="PID Piper Logo" width="128" height="128" />
</div>

# PID Piper

**The modern Blackbox log analyzer for FPV pilots.**

PID Piper helps you tune your drone with confidence. Drop in a `.bbl` or
`.bfl` log from Betaflight or INAV and get instant, interactive insights:
step response, filter performance, throttle spectrograms, and more — all
running locally on your machine.

<p align="center">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-blue">
  <a href="https://github.com/ishumilin/pid-piper/blob/master/LICENSE.md">
    <img alt="License" src="https://img.shields.io/badge/license-Freeware%20(Non--Commercial)-green">
  </a>
  <a href="https://www.pid-piper.shumil.in">
    <img alt="Website" src="https://img.shields.io/badge/website-www.pid--piper.shumil.in-blue">
  </a>
  <br>

</p>

<p align="center">
  <a href="https://apps.apple.com/app/pid-piper/id6782126510">
    <img alt="Download on the App Store" src="./.github/assets/app-store.svg" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://apps.apple.com/ch/app/pid-piper/id6782126510">
    <img alt="Download on the Mac App Store" src="./.github/assets/mac-app-store.svg" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=in.shumil.pid_piper">
    <img alt="Get it on Google Play" src="./.github/assets/google-play.svg" height="44">
  </a>
  &nbsp;&nbsp;
  <a href="https://get.microsoft.com/installer/download/9P2TBM5P2JMQ?referrer=appbadge">
    <img alt="Get it from Microsoft Store" src="https://get.microsoft.com/images/en-us%20dark.svg" height="44">
  </a>
</p>

![PID Piper Screenshot](https://www.pid-piper.shumil.in/screenshot.png)


## ⬇️ Download

Pick the right build for your machine on the
[Releases page](https://github.com/ishumilin/pid-piper/releases/latest):

| OS | Recommended file |
| --- | --- |
| macOS Apple Silicon | `PID-Piper-x.x.x-mac-arm64.dmg` |
| macOS Intel | `PID-Piper-x.x.x-mac-x64.dmg` |
| Windows x64 | `PID-Piper-x.x.x-win-x64-setup.exe` / `PID-Piper-x.x.x-win-x64-setup.msi` |
| Windows ARM64 | `PID-Piper-x.x.x-win-arm64-setup.exe` / `PID-Piper-x.x.x-win-arm64-setup.msi` |
| Linux x86_64 — Ubuntu/Debian | `PID-Piper-x.x.x-linux-amd64.deb` |
| Linux x86_64 — Fedora/RHEL | `PID-Piper-x.x.x-linux-x86_64.rpm` |
| Linux x86_64 — portable | `PID-Piper-x.x.x-linux-x86_64.AppImage` |
| Linux ARM64 — Ubuntu/Debian | `PID-Piper-x.x.x-linux-arm64.deb` |
| Linux ARM64 — Fedora/RHEL | `PID-Piper-x.x.x-linux-aarch64.rpm` |
| Linux ARM64 — portable | `PID-Piper-x.x.x-linux-arm64.AppImage` |

> **Heads-up:** macOS builds are **signed with an Apple Developer ID and
> notarized**, so they launch normally — no right-click-Open or `xattr`
> workaround needed. Windows builds are currently **unsigned**: if SmartScreen
> warns you, click "More info" → "Run anyway".


### Linux: which package should I download?

We publish three Linux formats:

- **Ubuntu / Debian:** prefer the **`.deb`**.
- **Fedora / RHEL:** prefer the **`.rpm`**.
- **Portable fallback:** use the **AppImage**.

> ⚠️ **Ubuntu 24.04+ AppImage users:** Ubuntu 24.04 restricts the AppImage
> sandbox via AppArmor. If the AppImage fails to launch, install the `.deb`
> instead.

### Verify your download (optional)

Every release includes:
- GitHub build provenance / attestations, and
- Sigstore (cosign) signatures (`.sig` + `.pem`) for each binary.

```bash
# Verify GitHub-native provenance attestations
gh attestation verify ./PID-Piper-<version>-<os>-<arch>.<ext> --owner ishumilin

# Verify cosign signature
cosign verify-blob \
  --certificate ./PID-Piper-<version>-<os>-<arch>.<ext>.pem \
  --signature   ./PID-Piper-<version>-<os>-<arch>.<ext>.sig \
  --certificate-identity-regexp "https://github.com/.*/pid-piper-source/.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  ./PID-Piper-<version>-<os>-<arch>.<ext>
```

## ✨ Features

### Time Trace
Overlay gyro / setpoint / motor traces with optional PID terms.
![Time Trace](https://www.pid-piper.shumil.in/time-trace.png)

### Step Response
Measure exactly how your drone reacts to stick input.
![Step Response](https://www.pid-piper.shumil.in/step-response.png)

### Filter Performance (PSD)
Visualize noise across frequencies.
![Filter Performance](https://www.pid-piper.shumil.in/spectral.png)

### Spectrograms (Time & Throttle)
Track resonance over time and per throttle %.
![Spectrogram](https://www.pid-piper.shumil.in/spectrogram.png)
![Throttle Spectrogram](https://www.pid-piper.shumil.in/throttle-spectrogram.png)

### PID Error
See how well the controller tracks setpoints in scatter plots.
![PID Error](https://www.pid-piper.shumil.in/pid-error.png)

### Flight Statistics
G-force, vibration, battery, GPS at a glance.

## 🔄 Auto-updates

PID Piper checks for updates in the background and installs them on next quit.
You can opt into the **Beta channel** in `Settings → Updates` to receive
pre-releases earlier.

## 🔒 Privacy

Your log files **never leave your computer**. The app uses anonymous error and
usage telemetry to help us fix bugs faster — see the
[Privacy Policy](https://github.com/ishumilin/pid-piper/blob/master/PRIVACY.md)
for full details. You can disable telemetry by blocking outbound traffic to
the configured endpoints.

## 📜 License

PID Piper is **freeware for personal, non-commercial use**. Commercial use
(including paid drone-tuning services) requires a separate license — see
[`LICENSE.md`](https://github.com/ishumilin/pid-piper/blob/master/LICENSE.md).

## 🐛 Bug reports & feedback

Please file issues on **this repository** (`ishumilin/pid-piper`) — the source
code lives in a separate private repository.

## ❤ Sponsor

If PID Piper is useful to you and you want to keep it free for everyone,
please consider [sponsoring on GitHub](https://github.com/sponsors/ishumilin) or supporting via Buy Me a Coffee.

<div align="center">
  <a href="https://www.buymeacoffee.com/ishumilin">
    <img alt="Buy Me A Coffee" src="https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?logo=buy-me-a-coffee&logoColor=black">
  </a>
</div>