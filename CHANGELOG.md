# Changelog

所有面向用户和运维的重要变更均记录在此文件。版本号遵循 [SemVer](https://semver.org/)，以 Git Tag (`vX.Y.Z`) 为唯一真源。

## [Unreleased]

## [1.2.5] - 2026-12-05

- 全站交互手感统一：菜单选单、实名购票人多选、确认框与文本/密码输入框全面支持 `Esc`（及多选 `b`）单键返回/取消，并在所有界面统一显示含 `Esc` 的快捷键提示条（同步 5 套语言包）。
- 界面视觉美化：统一卡片黄金阅读宽度（上限 96 列），横幅底部增加品牌横向渐变细分割线，状态栏底边框 `subtitle` 收纳版本与日志路径，优化表格标题与帮助/任务确认卡片样式，并支持超长选项行按显示列宽自动裁剪。
- CLI 代码结构整理：抽离纯脱敏与领域标签格式化模块 `brs/cli/formatters.py`（`ui.py` 保持向后兼容 re-export），新增 `menu.nav_result()` 消除 `task_wizard.py` 中的重复导航样板与死常量。

## [1.2.4] - 2026-12-04

- 简化项目搜索流程：去掉「最近关键词列表」选择步，直接进入关键词输入并自动预填上一次搜索的关键词。
- 「检测到上次任务，复用该配置？」由 `confirm` 改为统一单键菜单（支持 `1`/`2` 选择及 `b` 返回主菜单），消除 `Ctrl+C` 取消的不一致体验。
- 优化全局菜单交互：标题按终端中文/英文实际显示宽度自动裁剪防折行（复用任务名智能保留尾部提示），快捷键提示独立换行显示，移除底部重复的 `b`/`q`/`?` 导航菜单项并改为单键即时触发。

## [1.2.3] - 2026-12-04

- 默认启用 `BRS_IMPERSONATE=chrome124` 浏览器 TLS/HTTP2 指纹传输层（设为 `0`/`off`/`false`/`none` 可关闭并回退 `httpx`）。
- 修复非法 `BRS_IMPERSONATE` 模板名未触发 `BRS_IMPERSONATE_FALLBACK` 回退的缺陷：新增离线预检 `_profile_supported()`（含句柄显式关闭），移除 `ImpersonateTransport` 静默退化，并新增离线单元测试 `tests/test_impersonate.py`（纳入 `tests/run_all.py`）。
- `main.py --check` 新增「TLS 指纹」状态行（同步 5 套语言包），真实反映 `curl_cffi` 加载与模板可用性，不改变退出码。
- 补全 `HTTP_TRACE_REDACT=1` 脱敏覆盖：扩展实名/联系方式敏感字段（不误伤 `name`/`ctoken`/`project_name`），新增表单体与嵌套转义 JSON（含 `\uXXXX` 编码）脱敏规则及验收用例。
- `tools/verify_build.py --dist` 新增 `curl_cffi` 运行时扩展模块与动态库完整性校验，防止打包版静默降级。

## [1.2.2] - 2026-12-04

- 移除 `onnxruntime`（约 35MB）与本地点选求解模块（`brs/gt/model.py`、`click.py`、`models_mgr.py`），回收设置页模型下载菜单与短信缺模型拦截，本地仅保留 `PIL + numpy` 滑块 / 全页路径。
- 移除 `bili_ticket_gt_python`（PyO3/Rust 二进制扩展，约 18MB）依赖：项目实际只用到 `ClickPy.get_c_s` / `ClickPy.get_type` 两个 JSONP 接口，已按原实现线协议迁移为纯 Python 模块 `brs/gt/geetest_api.py`（仅用 `requests`）。`brs/gt/__init__.py`、`brs/geetest.py`、`brs/bili/gaia.py` 不再 import 该库；原 `simple_match_retry` 兜底随本地点选 ONNX 推理移除而删除（点选仍需配置 `GEETEST_SERVICE_URL` 远程求解）。同步从 `requirements.txt`、`requirements.lock`、`tools/build.py` 打包清单与 `--check` 可选依赖中移除。

## [1.2.1] - 2026-12-04

- 彻底移除 OpenCV（`cv2` / `opencv-python-headless`）依赖：`brs/gt/model.py` 与 `brs/gt/slide.py` 改用纯 `PIL + numpy` 实现图像解码、缩放、NMS、Canny 边缘检测与归一化互相关模板匹配，同步移除 `--check` 中的 `cv2` 项。
- 收紧 `tools/build.py` 的 Nuitka 排除列表（排除 `pygments`、`Crypto.SelfTest`、`numpy` 测试/冷门子包及 `PIL._avif` 等冷门图像插件），进一步压缩主程序与 standalone 发布包体积。

## [1.2.0] - 2026-12-04

- 移除 `scipy` 依赖（改用纯 `numpy` 实现等价算法），`opencv-python` 切换为 `opencv-python-headless`，收紧 Nuitka 打包排除项。
- 构建产物不再内置 `models/*.onnx`（大幅缩减发布包体积）；系统设置新增「验证码求解模型」入口，支持输入 ZIP 链接按需下载解压。
- 短信验证码登录在未配置远程求解且缺少本地模型时友好拦截，引导下载模型或改用扫码 / Cookie 登录。

## [1.1.1] - 2026-12-04

- 构建体系收敛为标准版 standalone 目录构建，自动输出 `build/BiliRush-v{version}-{sha}/` 与同名 `.zip`，删除冗余构建壳子。
- 版本元数据独立至 `brs/version.json`，移除 `.devN` 后缀，主界面 Banner 与 `--version` 统一显示 `v{version} ({sha})`。
- 清理过时归档文档（`docs/archive/`、`README.expert.md`）、失效脚本与遗留测试，合并 `requirements.txt` 并同步 `README.md`。

## [1.1.0] - 2026-12-03

### 修复（安全性与核心稳定性）
- 业务响应转储（`security412`）全量脱敏 URL、响应头、响应体与 Cookie。
- `DUPLICATE_ORDER`（100020/100021）按已存在订单成功路径处理并立即停止灌注。
- 收紧 `createstatus` 订单复核：仅明确未建单码判假票；429/412/网络/未知码保留订单号并标记未复核，避免重复下单。
- 拆分 412 与 429 计数，确保 429 限流不触发 412 停止；`SEAT_SOLD_OUT` 纳入售罄库存驱动。
- 默认 `retry_delay` 修正为 300ms；购买人信息连续错误增加上限退避；100044 与 GAIA 本地求解异步化；T-60 校时与 HTTP/2 复检与状态开关解耦。
- 修复 Ntfy 中文标题编码、Windows `CommandNotifier` 参数转义、simple 打包英文回退与执行面板状态色标。
- TimeSync 并发 NTP、跨 event loop 安全化、`device_state.json` 原子写与取消感知休眠。

### 体验与界面
- TUI 升级为青粉主题与渐变 Logo，优化状态栏卡片、表格对齐、语义结果卡、向导步骤条与宽屏双列执行面板。

### 配置与逻辑瘦身
- 精简 `.env.example` 至 12 个核心项，高级/调试变量归档至 `docs/ENV_ADVANCED.md`。
- 收敛 `brs/config.py` 僵尸属性与统一环境变量解析；下线 `SALE_PRE_RELEASE_ON_STATE` / `SALE_STATE_OPEN_EARLY_LEAD_MS`。
- 移除僵尸并发统计器 `AdaptiveConcurrency` 与假并发常量；独立采集轨默认关闭（全量 `HTTP_TRACE` 保持开启）。
- 简化开抢释放为单路径确定性等待，严格守住 `[T0, T0 + SALE_RELEASE_DEADLINE_MS]` 边界。
- 砍掉 CDN IP 池与设备池，收敛为单 CDN 直连 IP 与单设备指纹配置（自动兼容迁移旧 `store.json`）。

### 版本与构建
- 建立以 Git Tag 为唯一真源的版本管理机制，新增 `tools/release.py` 原子发版脚本；Nuitka 构建自动冻结版本与 7 位 short SHA，产物命名为 `BiliRush-v{version}-{sha}.exe`。

## [1.0.0] - 2026-12-03

- 基线快照。
