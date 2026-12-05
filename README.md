# YGBox 更新源

这个仓库只放两样东西：

- `remote.json` —— 客户端「设置 → 我的控制台」读取的更新配置
- GitHub Releases 里的 APK —— 客户端下载安装的包体

客户端配置地址：

```
https://raw.githubusercontent.com/a331412666/ygbox-update/main/remote.json
```

## 发新版

在本地项目里构建完成后：

```bash
YGBOX_GITHUB_REPO=a331412666/ygbox-update ./tools/release.sh 1.0.3 4 "更新日志" "公告"
```

脚本会：出包 → 建 Release 上传 APK → 算 sha256 → 改写 `remote.json` → push。

## 字段

```json
{
  "notice": "公告",
  "features": { "live": true, "download": true, "dlna": true,
                "danmaku": true, "local": true, "search": true },
  "update": {
    "versionCode": 4,
    "versionName": "1.0.3",
    "apkUrl": "https://github.com/.../releases/download/1.0.3/YGBox_1.0.3.apk",
    "changelog": "改了什么",
    "force": false,
    "sha256": "..."
  }
}
```

`versionCode` 必须大于客户端当前版本才会判定为更新；`force=true` 时客户端会拦截使用，只能升级。

`raw.githubusercontent.com` 有 CDN 缓存，push 后约 1~5 分钟生效。
