# 展厅多媒体播控公开构建仓库

本仓库只保存 GitHub Actions 构建定义与说明，不保存应用源码、证书、密钥或素材。应用源码在私有仓库 `gmono/zhanshi_media_control`。

- 通过只读 Deploy Key（Actions Secret `SOURCE_DEPLOY_KEY`）拉取私有源码。
- 仅仓库所有者手动触发：`gh workflow run build.yml -R gmono/zhanshi_media_control-build -f source_ref=main`（或完整 40 位 SHA）。
- 前端检查在 ubuntu-latest；Windows 构建（含 FFmpeg 7.1 预览流依赖）、Rust 测试与 PPT COM 探针在 windows-latest；Android 任务在 ubuntu-latest 构建 `aarch64 + x86_64` 通用调试 APK，并在 Pixel Tablet API 35 模拟器上运行 `scripts/android-smoke.mjs` 完成触摸与中继联调验收（启用 KVM，无 KVM 时用 `ANDROID_I_WANT_MY_TCG=yes`）。产物 `frontend-<sha>`、`windows-installer-<sha>`、`ppt-com-probe-<sha>`、`android-apk-<sha>`、`android-smoke-<sha>` 通过 Actions artifacts 下载，不提交到仓库。
- 签名、证书和口令只在本地使用，不上传本仓库。
