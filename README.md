# 家庭记账 AI · 独立版（3.0.0）

单机可跑的独立应用，**不再依赖家庭门户/反代/内网 VM**，可直接上飞牛应用中心（本地手动安装即可）。

## 3.0.0 新增：多账本 + 商户 / 标签

- **多账本**：右上角「账本 · 家庭账本 ▾」点一下可切换 / 新建 / 删除账本。每个账本的流水、预算、周期记账彼此独立，账户余额与库存共用
- 新建账本立即切过去；有流水的账本不让删（先清空再删）
- **商户**：记一笔时填「哪家店」，流水里跟在账户后面显示；AI 解析也会带出来
- **标签**：逗号分隔（如 `出差，可报销`），流水里显示成小蓝标
- 老数据自动迁移：升级后原有流水全部归到默认「家庭账本」，预算、周期、模板不受影响

## 2.3.0 新增：账目照片存档

- 拍小票 / 截付款图记账时，压缩后的图片随这笔一起存进应用数据目录的 `photos/`，数据库 `ledger.photo` 记录文件名
- 账单流水里，有照片的那笔会用缩略图替掉分类图标，点一下弹大图看原截图
- 手动「记一笔」也可以点「＋ 附付款截图」选图，不选照样能记
- `/api/ledger/add` 接收 `photo_b64`（`data:image/...`），`/api/ledger/list` 返回 `photo` 字段
- 顺手加固 `/photo/<file>`：只允许 `[A-Za-z0-9._-]` 文件名，挡路径穿越

## 相对老版本的关键变化

| 项 | 老版本（1.x） | 本版本（2.0） |
|---|---|---|
| 入口 | 门户 `/f/` + reverse_proxy 白名单 + `X-Fambook` 头 | 自己的 8813 端口，根路径 `/` |
| 登录 | HTTP Basic（浏览器弹窗） | 自带登录/注册页，session cookie，PBKDF2-SHA256 |
| 数据库 | `/var/lib/family/family.db` + 镜像 `/vol1` | 应用数据目录 `TRIM_PKGVAR/data/fambook.db`（fpk 里自动创建） |
| 气象/设备/NAS | 内网接口 | 已裁掉（`FAMBOOK_WEATHER=1` 才保留） |
| AI | 无 | 口语记账 / 月度分析 / 小票识别 + 自备 Key 配置页 |

## AI 怎么用

1. 进入应用 → 顶部 `🤖 AI` 或底栏「AI 记账」。
2. 「AI 接口配置」填：
   - **API Key**：你的在线模型 Key
   - **模型名**：如 `doubao-seed-1-6-250615`（火山方舟）或 `gpt-4o-mini`
   - **接口地址**：留空默认 `https://ark.cn-beijing.volces.com/api/v3`（OpenAI 兼容接口均可）
3. 三块能力：
   - **说人话就记账**：输入「昨天海底捞外卖 68 微信付的」→ 解析成金额/分类/账户/备注 → 确认后入账
   - **月度财务分析**：按月生成一段小结（收入、支出、结余、最该注意的一项、一条省钱建议）
   - **拍照/截图记账**：上传小票或支付截图 → 识别金额、商户、日期、分类 → 确认后入账
4. **没填 Key 也能用**：文字记账走本地规则（正则提金额 + 关键词猜分类），界面会标注「本地规则识别」；拍照识别必须有 Key。

> Key 存在你自己的 SQLite 里（`ai_cfg` 表），不会外传；留空保存不会覆盖已存的 Key。

## 安装到飞牛 NAS

- **本地手动安装（不需要证书、不需要审核）**：应用中心 → 左下角「手动安装」→ 选 `fambookai.fpk`；或 SSH 执行 `appcenter-cli install-fpk /path/fambookai.fpk`
- 装好打开应用，第一屏就是登录页；**第一次先点「注册一个」**，第一个注册的账号自动是管理员。
- 端口 8813（manifest 已声明），装的时候如果 8813 被老版「家庭记账」占用，先在应用中心停掉/卸载老版。

## 上架到应用中心（正式版）

1. 打开 <https://developer.fnnas.com> 注册成为开发者。
2. 平台下发 `developer.key` / `developer.crt`，本地执行：
   ```bash
   fnpack cert import developer.key developer.crt
   fnpack build            # 不再加 --nosign
   ```
3. 在开发者平台「我的应用」提交 fpk、图标、截图、简介，等待审核。
4. 未签名的 `--nosign` 包只能本地调试，不能过审；也不需要 GitHub。

## 源码结构

```
fambook-ai/
├── manifest            # appname=fambookai, version=2.0.0, service_port=8813
├── app/
│   ├── app.py          # 单文件应用（HTTP 服务 + 前端页面 + AI 后端）
│   └── ui/             # 启动入口配置：url=/login, allUsers=true
├── cmd/                # 启停脚本（main 用 TRIM_APPDEST/app.py 起服务）
├── config/             # privilege / resource（数据目录 fambookai/data）
├── ICON.PNG, ICON_256.PNG
└── fambookai.fpk       # 已打好的安装包
```

## 环境变量（cmd/main 已设好，手动跑也可用）

| 变量 | 默认 | 说明 |
|---|---|---|
| `FAMBOOK_DATA` | `../data` | 数据库与 photos 目录 |
| `FAMILY_PORT` | `8813` | 监听端口 |
| `FAMILY_BIND` | `0.0.0.0` | 绑定地址 |
| `FAMBOOK_WEATHER` | `0` | 置 1 才保留气象/设备/NAS 视图 |

本地直接调试：
```bash
cd fambook-ai/app && FAMBOOK_DATA=/tmp/fa_data FAMILY_PORT=8899 python3 app.py
```
