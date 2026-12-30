# 羊了个助手 · 每日地图

本仓库用于分发[羊了个助手](https://github.com/huanGrass/YangLeGeZhuShou)的每日挑战和大世界地图数据。助手源码、安装包和问题反馈请前往[主仓库](https://github.com/huanGrass/YangLeGeZhuShou)。

## 地图文件

日期以北京时间为准。每日挑战和大世界合并为一份 UTF-8 JSON，经 Gzip 压缩后存放在 [maps 目录](maps/) 下，文件名为 `YYYY-MM-DD.json.gz`。

地图可包含牌位和遮挡关系、各图案总数、固定特殊牌位置及变色牌的图案数量。随机出现的闪电牌只记录数量。请勿提交原始缓存、截图、账号信息或个人对局记录。

## 下载与验证

将下方地址中的日期替换为目标日期。

```text
https://api.github.com/repos/huanGrass/YangLeGeZhuShou-Maps/contents/maps/YYYY-MM-DD.json.gz?ref=main
```

使用 GitHub Contents API 的默认 JSON 响应时，先对 `content` 字段做 Base64 解码，再用 Gzip 解压并读取 JSON。如果 API 请求受限，可以通过以下备用地址直接下载 Gzip 文件，跳过 Base64 解码。

```text
https://raw.githubusercontent.com/huanGrass/YangLeGeZhuShou-Maps/main/maps/YYYY-MM-DD.json.gz
```

建议缓存已验证的当日文件。当天文件尚未发布、下载失败或开局结构不匹配时，客户端应继续使用本地地图学习。

[API 测试](https://api.github.com/repos/huanGrass/YangLeGeZhuShou-Maps/contents/probe.json.gz?ref=main) 和 [直链测试](https://raw.githubusercontent.com/huanGrass/YangLeGeZhuShou-Maps/main/probe.json.gz) 提供同一个压缩文件。 `probe.json.gz` 解压后为 `{"test":"ok"}`，仅用于检查下载流程。
