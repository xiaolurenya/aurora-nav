# 飞牛开发者中心签名打包

官方流程（依据 developer.fnnas.com/docs/cli/fnpack）：

1. 开发者中心「开发者证书」页点「下载证书」，得到 `developer.crt`。
2. 把 `developer.crt` 放到：

    /vol4/@appdata/deepseek.harness/home/fnos-dev-certs/developer.crt

   同目录应已有 `developer.key`（私钥，禁止上传/公开）。
3. 在项目根目录执行：

    bash scripts/pack-fpk-official.sh

   脚本会用 `tools/fnpack-1.3.3-linux-amd64` 执行 `cert import` 和签名 `fnpack build`，
   产出项目根目录 `aurora-nav.fpk`（签名包），发布到 GitHub Release 时另存为 `aurora-nav-signed.fpk`，可直接到开发者中心「应用详情/上传版本」上传。

## 开发者中心填写

- **注册包名**：`aurora-nav`（创建后不可改；与 `manifest.appname` / 桌面入口 ID / 数据目录 / 网关前缀一致，保证已装用户升级不丢数据）
- **应用名称**：`星澜书签`；上传版本后平台会以 manifest 的 `display_name` 为准
- **上传文件**：Release 里的 `aurora-nav.fpk` 或 `aurora-nav-v1.5.1-signed.fpk`（同一个签名包）

注意：
- 没放正式 `developer.crt` 时脚本会停止，不会用测试证书签名。
- 现有 Release / GitHub 上的 FPK 已是官方签名包，可直接上传开发者中心；不要再用手写 tar 的未签名包。

## 当前状态

- 正式证书已导入：`fnOS Development: dev_86f885a9b8 (9366774807)`，签发机构 `fnOS App Center CA`，有效期至 2027-12-02。
- 签名包应包含 `META-INF/developer.crt`、`META-INF/signature.json`、`META-INF/checksums.json`。
- `fnpack cert status` 依赖 `HOME`；本项目脚本使用独立 `.fnpack-home`，不要用系统默认 HOME 查状态。
