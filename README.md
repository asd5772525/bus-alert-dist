# bus-alert-dist

公交到站提醒（`com.haru.busalert`）的公开发布仓库。这里没有源码，只存放 App 运行时读取的两类数据：
**接口参数**（`api/profile.json`）和 **安装包发布**（GitHub Releases）。
所有内容都由 CI 自动写入，请不要手动修改；本 README 同样由 CI 从源码仓库同步。

```
bus-alert-dist/
├── README.md
└── api/
    └── profile.json      # 车来了接口参数，App 的首选参数源
Releases
└── vX.Y                  # 每个版本一个 Release
    ├── BusAlert-X.Y.apk
    └── version.json
```

---

## 1. `api/profile.json` —— 接口参数

### 数据结构

```jsonc
{
  "name":   "miniapp",            // 参数档位："miniapp"（微信小程序）| "h5"（网页版），决定 App 用哪套基础参数做底
  "salt":   "qwihrnbtmj",         // 签名盐：cryptoSign = md5('"k1"="v1"&"k2"="v2"…' + salt)
  "aes":    "FF32AE…4B42",        // 32 字符 AES-256-ECB 密钥，用于解密响应中的 data.encryptResult（PKCS7）
  "common": { "v": "3.11.28", "src": "weixinapp_cx", … },   // 每个请求都带的公共 query 参数，按此顺序参与签名
  "headers":{ "User-Agent": "…", "Referer": "https://servicewechat.com/…/page-frame.html", … },
  "source": "github:2107596808/hacs-chelaile"               // 本次参数来自哪个上游，仅用于排查
}
```

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `aes` | string(32) | 是 | 响应解密密钥；为空时整个文件视为无效 |
| `name` | string | 否 | `miniapp`（默认）/ `h5` |
| `salt` | string | 否 | 签名盐，缺省用档位内置值 |
| `common` | object<string,string> | 否 | 公共参数，逐键覆盖内置值；签名按参数顺序拼接，新键追加在末尾 |
| `headers` | object<string,string> | 否 | 请求头，逐键覆盖；`Referer` 中的小程序版本号应与 `common.v` 匹配 |
| `source` | string | 否 | 上游来源 |

### App 端读取方式（`core/Api.java`）

- 访问地址（编译时写入 `Gen.PARAMS_URLS`，按顺序尝试）：
  1. `https://cdn.jsdelivr.net/gh/asd5772525/bus-alert-dist@main/api/profile.json`（国内可达）
  2. `https://raw.githubusercontent.com/asd5772525/bus-alert-dist/main/api/profile.json`
- **被动更新**：接口返回签名错误/解密失败时进入 `recover()`，候选顺序为
  本仓库 → 上游开源项目常量文件 → 车来了 H5 页面抓取 → 内置小程序参数 → 内置 H5 参数，
  每个候选都要通过 `healthy()`（`query!nSearch.action` + `line!encryptedLineDetail.action`）才会启用。
- **主动同步**：`Api.syncPrimary()` 每 20 小时最多一次，本仓库的参数与当前不同且健康检查通过即切换。
- 解析时先以内置 `name` 档位为底，再用文件里的 `salt/aes/common/headers` 覆盖，所以字段缺失不会导致崩溃。

### 写入方式

源码仓库的 `Sync API params` 工作流（每 6 小时）运行 `tools/sync_params.py`：
抽取规则与 `Api.java` 完全一致，对真实接口做健康检查，**参数变化且检查通过才提交**，提交后刷新 jsDelivr 缓存。
上游失效时保留现有文件不动。

---

## 2. Releases —— 安装包与版本信息

### 发布约定

| 项 | 规则 |
|---|---|
| tag | `vX.Y.N`（每次推送 main 自动发，N 为编译序号）或手动 tag `vX.Y`，与 App `versionName` 一致（去掉 `v`） |
| 安装包 | `BusAlert-X.Y.apk`，固定签名证书，可覆盖安装 |
| Release 说明 | 第一行固定为 `versionCode=N`，其后是本版提交记录 |
| versionCode | `100 + CI 编译序号`，单调递增 |

### `version.json`

```json
{
  "versionCode": 123,
  "versionName": "3.2",
  "url": "https://github.com/asd5772525/bus-alert-dist/releases/download/v3.2/BusAlert-3.2.apk",
  "notes": "versionCode=123\n\n- …"
}
```

### App 端读取方式（`Updater.java`）

- 默认检查地址 `https://api.github.com/repos/asd5772525/bus-alert-dist/releases/latest`（编译时写入 `Gen.UPDATE_URL`）。
- 解析 GitHub Release JSON：`tag_name` → 版本名，`body` 中的 `versionCode=N` → 精确比较，`assets[]` 中第一个 `.apk` 的 `browser_download_url` → 下载地址。
  若地址返回的是上面的 `version.json` 结构也能识别（自建更新源时使用）。
- 下载经 `DownloadManager`，可在 App 设置中配置加速前缀（`updMirror`，拼在下载地址前），下载完成后拉起系统安装器。

---

## 3. 兼容性承诺

- `profile.json` 只增不删字段；新增字段旧版 App 会忽略。
- Release 说明第一行的 `versionCode=N` 格式不变，旧版 App 依赖它判断是否有更新。
- 仓库名或路径变更会让已安装的 App 失去更新渠道，如需迁移请保留本仓库并在旧地址继续发布一个过渡版本。
