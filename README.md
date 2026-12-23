# Pymss Studio — Unofficial Linux Builds

Independent packaging-only fork of [Pymss Studio](https://github.com/pymss-project/pymss-studio), a local desktop workspace for music source separation, batch processing, stem editing, transcription and mix export.

<img src="./images/screenshots/separate/batch/en-light.webp" alt="Pymss Studio batch separation workspace" width="900" />

## Install

[Download the latest Linux release](https://github.com/ChrisTorng/pymss-studio-linux/releases/latest): download the amd64 DEB, install script, runtime setup script and checksums. Build targets Ubuntu 22.04; package installation checks cover Ubuntu 22.04, 24.04 and 26.04.

```sh
bash ./install-linux-deb.sh ./pymss-studio_<version>_amd64.deb
bash ./setup-linux-runtime.sh cuda   # or cpu
```

Linux runtime is set up via the script; existing configured runtimes are retained on upgrade. [LINUX.md](LINUX.md) covers requirements, compatibility, limitations and troubleshooting. Linux builds are independent of upstream Windows/macOS releases.

## Upstream documentation

[Features, usage and official releases](https://github.com/pymss-project/pymss-studio) · [pymss core](https://github.com/pymss-project/pymss). Local audio processing; model/runtime downloads require network access. All application credits belong to upstream maintainers. This fork is not affiliated or endorsed.

[AGPL-3.0 License](LICENSE). Dependencies, checkpoints and third-party tools retain their own terms.
