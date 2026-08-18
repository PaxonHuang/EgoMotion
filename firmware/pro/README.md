# EgoMotion firmware

Demo1 固件正式位置。按 ADR-002，Demo1 采 `firmware/pro/` 的 **native ESP-IDF** 工程。

> 状态：本轮（2026-08-19）仅占位，**未进入 Phase 1B 代码开发**。
>
> Phase 1B 将在此目录新建 ESP-IDF 工程（`CMakeLists.txt` + `main/` + `components/`），实现单颗 LSM6DSV16X driver。
>
> HKVT-M3A driver 已于 Phase 1A 在 **EgoGlove 实现仓** `firmware/shared/` 完成（commit `f29f398`），作为 ESP-IDF component 复用，protocol 层纯 C 不依赖 HAL。
>
> `firmware/lite/`（PlatformIO+Arduino，已验证 M2 单 IMU+Madgwick）仍在 EgoGlove，不在本仓。
