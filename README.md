# Past Paper Tracker

一个单用户的 Notion 风格 Past Paper Tracker：用来按单元、考季、卷别、分数和批改状态记录刷过的试卷。后端是 Flask + SQLite，前端是原生 HTML / CSS / JavaScript，无需 Node 构建。

这是我为自己准备 IAL / EDX 等考试时写的小工具：EDX 大表查看全部试卷，S1 / M1 / D1 / FP3 小表按单元查看；手机上也能用。

> 我的私人实例：<https://shuibuxing.com.cn/private/>（单用户，需登录；不开放注册）

![点击表头列筛选，支持状态、年份、月份等多选组合（演示数据）](docs/screenshots/tracker-status-filter.png)

![单元目标与自动进度（演示数据）](docs/screenshots/tracker-unit-goal.png)

![每日学习计划与考试倒计时（演示数据）](docs/screenshots/tracker-study-planner.png)

> 截图里的记录是在临时数据库中生成的演示数据，不是线上数据。

## 功能

- **多张表**：`EDX` 大表（全部单元）以及 `S1`、`M1`、`D1`、`FP3` 四个默认单元表，可以在侧边栏新建自己的小表；
- **字段**：
  - 单元
  - 年份：2022–2027
  - 月份：`01 · Jan`（蓝）/ `06 · Jun`（绿）/ `10 · Oct`（紫）
  - 卷别：`全球卷 · Global` / `A卷（国内卷）`
  - 分数（自由文本，例如 `68/75`）
  - 完成日期（`YYYY-MM-DD`）
  - Status
  - 备注
- **Status 流程**：`待完成 · Pending`（新行默认）→ `待批改 · To be marked` → `批改中 · Marking` → `待修正 · Under review` → `已修正 · Corrected` → `已完成 · Done`；
- **表格内直接编辑**：年份、月份、卷别、分数、完成日期、Status 都在行内修改，失焦或回车自动保存；
- **详情抽屉**：点行右侧的铅笔，或点备注单元，打开抽屉编辑长备注、状态、分数、日期等；
- **删除**：行右侧垃圾桶按钮 / 抽屉里的删除按钮，都有确认；
- **点击表头列筛选**：单元、年份、月份、卷别、分数、完成日期、Status、备注都可以点击列标题打开筛选面板；同一列可多选（任一满足），不同列之间同时满足；选项旁带数量；完成日期还支持 `从 / 到` 日期范围；筛选后的结果可用“导出 CSV”下载（UTF-8 BOM，Excel 可直接打开）；
- **筛选状态总可见**：已选筛选会显示为可点击移除的 chips，并有一个“清除全部”；旧的工具栏 Status 下拉已整合进表头筛选；
- **每个单元的目标**：点开任意单元 →「设定目标」，可选择起止年份、可选的月份 / 卷别、以及可选的目标份数。**留空目标份数时**，范围内已录入的试卷全部算作目标（之后新增的也会计入）；填了目标份数则按固定目标算；
- **目标进度自动更新**：只有 Status 为 `已完成 · Done` 的试卷计入“已完成”，其余状态都是未完成；改变任意一行的 Status 后，进度条和百分比立即重算；顶部还会显示所有已设目标单元的总进度；目标达成时卡片变为绿色「已完成」样式；
- **目标管理**：`PUT /api/units/<id>/goal` 保存 / 修改，`DELETE /api/units/<id>/goal` 清除；迁移会新建 `unit_goals` 表，不改已有数据或登录设置；
- **每日学习计划**：EDX 顶部会按每门考试日期和每周可用时间，自动计算今天该刷哪些卷子（默认统计 2023 年及以后，包含全球卷 / A卷）；任务按考试先后和每个单元剩余数量均衡分配到考前，考试日不排新卷。计划里可以一键「完成」，也可以照常改表格的 Status —— 进度变化后会立刻重新排计划；每天 20:00 后显示下一天。右上角「计划设置」可以改考试日期、每周可用分钟、每份预计时长和统计起始年份；设置 API 为 `PUT /api/study-plan`，保存在 `settings.study_plan` JSON 中；
- **列表操作**：按年份 / 月份 / 备注等关键词搜索、按考季 / 最近修改 / 最近添加排序；
- **主题**：浅色 / 深色一键切换，选择保存到 `localStorage`（`frc-tracker-theme`）；
- **响应式**：窄屏有顶部导航和可展开的侧边栏。

## 技术栈

- Python 3.12 / Flask 3 / Gunicorn 20
- SQLite（单文件，WAL）
- 原生 HTML + CSS + JavaScript，无第三方前端依赖、无打包步骤

## 本地运行

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 第一次：创建数据库并设置访问密码（密码从 stdin 读取，至少 8 位）
python3 app.py set-password

# 本地直接用 HTTP 开发时，需要把 Cookie 改成非 Secure、根路径
PRIVATE_COOKIE_SECURE=0 PRIVATE_COOKIE_PATH=/ PRIVATE_DATA_DIR=./data \
  gunicorn --workers 1 --threads 4 --bind 127.0.0.1:8000 app:app
```

然后打开 <http://127.0.0.1:8000/>。

Windows PowerShell 里等价的环境变量写法是：

```powershell
$env:PRIVATE_COOKIE_SECURE = "0"
$env:PRIVATE_COOKIE_PATH = "/"
$env:PRIVATE_DATA_DIR = "./data"
gunicorn --workers 1 --threads 4 --bind 127.0.0.1:8000 app:app
```

### 生产部署示例（Caddy + HTTPS）

生产默认值假设应用挂在 `/private/` 路径下，并且前面有 HTTPS：

```caddyfile
example.com {
    redir /private /private/ 302

    handle_path /private/* {
        reverse_proxy 127.0.0.1:8000
    }
}
```

Cookie 默认 `Secure; HttpOnly; SameSite=Lax; Path=/private`。Caddy 会自动为域名申请 / 续期证书。`pastpaper-tracker.service` 是一个 systemd 单元示例（Gunicorn，127.0.0.1:8000，SQLite 数据在 `data/`）；路径按你的服务器改。

### 配置项

| 环境变量 | 默认 | 说明 |
| --- | --- | --- |
| `PRIVATE_DATA_DIR` | `./data` | SQLite、会话密钥的存放目录；首次运行会创建 |
| `PRIVATE_COOKIE_SECURE` | `1` | 是否给会话 Cookie 加 `Secure`；本地纯 HTTP 开发时设为 `0` |
| `PRIVATE_COOKIE_PATH` | `/private` | 会话 Cookie 的 Path；本地直接跑在根路径时设为 `/` |

首次运行 `set-password` 后，密码只以加盐哈希存在数据库里；`data/secret_key`、数据库和备份都不会进入仓库。

## 测试

```bash
# 本地 API / 校验 / 认证 / CSRF / 迁移测试（无需线上环境）
python3 tests/test_private_app.py
python3 tests/test_migration.py
python3 tests/test_tracker_goals.py
python3 tests/test_tracker_plan.py

# 临时数据库 + 本地服务的 Playwright E2E：列筛选、目标设定 / 进度 / 清除（不碰线上）
python3 tests/ui_check_tracker_filters.py

# 学习计划 E2E：临时库 + 假时钟，配置考试日期 / 课表后用 52 份卷子检查自动排程、完成与实时重排
python3 tests/ui_check_tracker_planner.py
```

UI 冒烟测试用 Playwright 驱动本机 Edge，默认访问本地 `http://127.0.0.1:8080/private/`；可以覆盖：

```bash
pip install playwright
export PRIVATE_TEST_PASSWORD='your-local-test-password'
python3 tests/ui_check.py

# 例如自己的 HTTPS 实例
PRIVATE_TEST_BASE='https://example.com/private/' PRIVATE_TEST_PASSWORD='...' python3 tests/ui_check.py
```

`tests/ui_check.py` 会通过真实 UI 新建并在最后删除一条测试记录，请只在自己拥有、且同意写入测试数据的实例上运行；密码只从环境变量读取，不写入仓库。测试截图写到 `tests/shots/`（已在 `.gitignore` 中）。

## 安全与隐私

- 单用户密码登录，密码哈希（Werkzeug `generate_password_hash`），不存明文；
- 登录失败限流：同一 IP 5 分钟内最多 5 次失败；
- 所有修改请求需要登录 Cookie + `X-CSRF-Token` 双重校验；
- 修改密码会递增 `auth_version`，使所有旧会话失效（`set-password` 也会）；
- 会话 Cookie：`HttpOnly`、`SameSite=Lax`、生产默认 `Secure`；
- 响应带 CSP、`X-Frame-Options: DENY`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`；
- 请求体上限 128 KB，SQLite 用参数化查询，更新做字段白名单校验；
- 旧版数据库（带 `title` 字段和旧 `status` CHECK 约束）启动时自动迁移，且不修改密码 / `auth_version`。

## 项目结构

```text
.
├─ app.py                       # Flask 路由、认证、SQLite schema / 迁移
├─ templates/index.html
├─ static/
│  ├─ app.js                    # 前端状态、API 调用、行内编辑、抽屉、弹窗
│  ├─ style.css / dark.css      # 浅色 / 深色主题
│  ├─ theme.js
│  └─ favicon.svg
├─ requirements.txt
├─ pastpaper-tracker.service    # systemd 示例
├─ tests/test_private_app.py    # API / 校验 / CSRF 测试
├─ tests/test_migration.py      # 旧库迁移测试
├─ tests/test_tracker_goals.py  # 单元目标 API / 范围 / 自动与固定目标 / 进度
├─ tests/test_tracker_plan.py   # 学习计划设置 API / 校验
├─ tests/ui_check_tracker_filters.py # 列筛选 + 目标 UI 的临时库 E2E
├─ tests/ui_check_tracker_planner.py # 每日计划 UI 的临时库 E2E
├─ tests/ui_check.py            # Playwright UI 冒烟测试
├─ docs/screenshots/
└─ LICENSE
```

## License

[MIT](LICENSE) © 2026 Chyyshuai
