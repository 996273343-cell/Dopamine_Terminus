# Dopamine + Terminus (Experimental Rootless Branch)

Bản tích hợp thử nghiệm kết hợp nền tảng rootless jailbreak [`opa334/Dopamine`](https://github.com/opa334/Dopamine) với kernel read/write exploit [`Revealer-team/Terminus`](https://github.com/Revealer-team/Terminus) (iOS 27.0 – 27.2.1) và PPL bypass `momentarius` (A12/A13).

---

## Những gì đã tích hợp
1. **`Application/Dopamine/Exploits/terminus/`**:
   - `Info.plist`: khai báo `DPExploitType = Kernel`, `DPSupportedRanges` `27.0` – `27.2.1`.
   - `terminus.h` / `terminus.m`: wrapper cầu nối `krw_init`, `krw_deinit`, `krw_kreadbuf`, `krw_kwritebuf` và `kernelSlide` vào `gPrimitives` / `gSystemInfo` của `libjailbreak`.
   - Đầy đủ mã nguồn `krw/`, `kaslr/`, `third_party/libgrabkernel2`, `third_party/partial` và 12 ANE template `.hwx` (đã copy vào `Application/Dopamine/Resources/`).
2. **`Application/Dopamine/Exploits/momentarius/Info.plist`**:
   - Đã mở rộng `DPSupportedRanges -> End` lên `27.2.1` để ghép cặp với `terminus` trên A12/A13.
3. **`Application/Dopamine.xcodeproj/project.pbxproj`**:
   - Đã khai báo target `terminus.framework` (`-lcompression`, `-lz`) và nhúng vào `Dopamine.app`.

---

## Yêu cầu Build
- **Không build được trên macOS Big Sur / Xcode 13.2.1** (do project dùng `objectVersion = 70` / `PBXFileSystemSynchronizedRootGroup` của Xcode 16+ và SDK mới).
- Build thông qua **GitHub Actions (`macos-latest`)** bằng workflow `.github/workflows/main.yml` (tự cài Xcode mới nhất, Procursus, Theos, `trustcache`, `libarchive` và tải bootstrap).

---

## Lưu ý kỹ thuật trước khi chạy trên máy thật (iOS 27.0 – 27.2.1)
- Phần `BaseBin` (`libjailbreak` signatures/offsets, `launchdhook`, `systemhook`, `trustcache`, `ElleKit`) và các offset `pmap` / GFX signature trong `momentarius` cần được đối chiếu và cập nhật thêm cho XNU iOS 27.x để chạy ổn định trên thiết bị thật.
