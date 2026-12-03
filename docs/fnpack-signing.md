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

## 固定配置

包名、显示名、开发者、短名、平台与 socket 用途统一写在 [fpk/appcenter.json](<../fpk/appcenter.json>)。以后更新 FPK 只改版本号，`scripts/pack-fpk-appcenter.sh` 会自动读取这份配置；**注册包名永远固定为 `com.xiaolu.xinglan`**。

## 开发者中心填写

- **注册包名**：`com.xiaolu.xinglan`（反向域名格式，创建后不可改；${''}fnpack 1.3.3 要求入口 ID `com.xiaolu.xinglan.Application` ≤ 32 字符）
- **应用名称**：`星澜书签`
- **上传文件**：`xinglan-appcenter-v1.5.3-signed.fpk`
- 这个上架专用包入口改为端口服务（`type:url` + `${wizard_app_port}` + `url:"/"`），避开点号 appname 与统一网关路径的兼容问题。旧本地包继续给已装用户保留。

注意：
- 没放正式 `developer.crt` 时脚本会停止，不会用测试证书签名。
- 上架专用包由 `scripts/pack-fpk-appcenter.sh` 生成；普通本地包由旧流程保留。
- 现有镜像 `xiaoluya/aurora-nav:1.5.1` 已支持动态 `GATEWAY_PREFIX`，无需重新打镜像。

## v1.5.3 应用中心修正

- 修开发者中心安装后打开 `Not Found`：专用包不再使用 `/app/xinglan` 网关入口，改回飞牛已实装的端口服务方式。
- 应用介绍去掉表格和多余空行，文字更紧凑。
- `maintainer` / `distributor` 改为「小路人」。
- 最终包：`xinglan-appcenter-v1.5.3-signed.fpk`。

## 当前上架包约束

- `platform = x86`
- 不挂载 `/var/run/docker.sock`
- 注册包名固定为 `com.xiaolu.xinglan`
