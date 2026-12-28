# Dopamine + Terminus (Experimental Rootless Branch)

> [Tiếng Việt](#tiếng-việt) · [English](#english)

---

## Tiếng Việt

Bản tích hợp thử nghiệm kết hợp nền tảng rootless jailbreak [`opa334/Dopamine`](https://github.com/opa334/Dopamine) với kernel read/write exploit [`Revealer-team/Terminus`](https://github.com/Revealer-team/Terminus) (iOS 27.0 – 27.2.1) và PPL bypass `momentarius` (A12/A13).

### Những gì đã tích hợp
1. **`Application/Dopamine/Exploits/terminus/`**:
   - `Info.plist`: khai báo `DPExploitType = Kernel`, `DPSupportedRanges` `27.0` – `27.2.1`.
   - `terminus.h` / `terminus.m`: wrapper cầu nối `krw_init`, `krw_deinit`, `krw_kreadbuf`, `krw_kwritebuf` và `kernelSlide` vào `gPrimitives` / `gSystemInfo` của `libjailbreak`.
   - Đầy đủ mã nguồn `krw/`, `kaslr/`, `third_party/libgrabkernel2`, `third_party/partial` và 12 ANE template `.hwx` (đã copy vào `Application/Dopamine/Resources/`).
2. **`Application/Dopamine/Exploits/momentarius/Info.plist`**:
   - Đã mở rộng `DPSupportedRanges -> End` lên `27.2.1` để ghép cặp với `terminus` trên A12/A13.
3. **`Application/Dopamine.xcodeproj/project.pbxproj`**:
   - Đã khai báo target `terminus.framework` (`-lcompression`, `-lz`) và nhúng vào `Dopamine.app`.

### Yêu cầu Build (macOS & Xcode)
- **macOS hỗ trợ**: **macOS Sonoma 14.5 trở lên** hoặc **macOS Sequoia 15.x** *(không build được trên macOS Big Sur 11 / Monterey 12 / Ventura 13)*.
- **Xcode hỗ trợ**: **Xcode 16.0 trở lên** (khuyên dùng **Xcode 16.2 – 16.4** hoặc `latest-stable`), vì project sử dụng định dạng `objectVersion = 70` (`PBXFileSystemSynchronizedRootGroup`) và target deployment `26.1`.
- **Công cụ đi kèm**: `Theos`, `Procursus` (`ldid`, `trustcache`, `findutils`, `coreutils`, `sed`), `gmake`, `libarchive`.
- **Build nhanh qua GitHub Actions**: chạy workflow `.github/workflows/main.yml` (`runs-on: macos-latest`, tự cài Xcode `latest-stable` + toàn bộ toolchain và chạy `gmake NIGHTLY=1`).

### Lưu ý kỹ thuật trước khi chạy trên máy thật (iOS 27.0 – 27.2.1)
- Phần `BaseBin` (`libjailbreak` signatures/offsets, `launchdhook`, `systemhook`, `trustcache`, `ElleKit`) và các offset `pmap` / GFX signature trong `momentarius` cần được đối chiếu và cập nhật thêm cho XNU iOS 27.x để chạy ổn định trên thiết bị thật.

---

## English

Experimental integration combining the [`opa334/Dopamine`](https://github.com/opa334/Dopamine) rootless jailbreak platform with the [`Revealer-team/Terminus`](https://github.com/Revealer-team/Terminus) kernel read/write exploit (iOS 27.0 – 27.2.1) and the `momentarius` PPL bypass (A12/A13).

### What Was Integrated
1. **`Application/Dopamine/Exploits/terminus/`**:
   - `Info.plist`: declares `DPExploitType = Kernel`, `DPSupportedRanges` `27.0` – `27.2.1`.
   - `terminus.h` / `terminus.m`: wrapper bridging `krw_init`, `krw_deinit`, `krw_kreadbuf`, `krw_kwritebuf`, and `kernelSlide` into `libjailbreak`'s `gPrimitives` / `gSystemInfo`.
   - Full `krw/`, `kaslr/`, `third_party/libgrabkernel2`, `third_party/partial` sources and all 12 ANE `.hwx` templates (also copied to `Application/Dopamine/Resources/`).
2. **`Application/Dopamine/Exploits/momentarius/Info.plist`**:
   - Extended `DPSupportedRanges -> End` to `27.2.1` to pair with `terminus` on A12/A13 devices.
3. **`Application/Dopamine.xcodeproj/project.pbxproj`**:
   - Added `terminus.framework` target (`-lcompression`, `-lz`) and embedded it into `Dopamine.app`.

### Build Requirements (macOS & Xcode)
- **Supported macOS**: **macOS Sonoma 14.5+** or **macOS Sequoia 15.x** *(not supported on macOS Big Sur 11 / Monterey 12 / Ventura 13)*.
- **Supported Xcode**: **Xcode 16.0+** (recommended **Xcode 16.2 – 16.4** or `latest-stable`), required by `objectVersion = 70` (`PBXFileSystemSynchronizedRootGroup`) and deployment target `26.1`.
- **Dependencies**: `Theos`, `Procursus` (`ldid`, `trustcache`, `findutils`, `coreutils`, `sed`), `gmake`, `libarchive`.
- **GitHub Actions Build**: run `.github/workflows/main.yml` (`runs-on: macos-latest`, automatically sets up `latest-stable` Xcode + toolchain and runs `gmake NIGHTLY=1`).

### Runtime Notes (iOS 27.0 – 27.2.1)
- `BaseBin` (`libjailbreak` signatures/offsets, `launchdhook`, `systemhook`, `trustcache`, `ElleKit`) as well as `momentarius` `pmap` offsets and GFX firmware signatures still require verification/updates against iOS 27.x XNU for full on-device stability.
