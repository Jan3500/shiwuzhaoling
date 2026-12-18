# 找到啦 · 校园失物招领

一个用 **Flask + Jinja2 + JSON 文件** 完成的校园失物招领小项目：可以发布「拾物招领 / 寻物启事」，按关键词和条件筛选，提交「认领 / 归还登记」，并自动更新信息状态。

项目结构参考了 `DemoCodes.zip` 里的 `demo_cuc_events`：`app.py` 集中写路由，`data/*.json` 存数据，`templates/base.html` 做模板继承，使用 `flash` 提示、自定义 404 和 JSON 接口。

> 示例数据中的姓名、学号、电话、微信号、邮箱均为虚构或占位，仅用于演示。

## 页面预览

失物广场首页：

![失物广场首页](docs/screenshots/home.png)

发布信息页：

![发布信息页](docs/screenshots/publish.png)

更多页面截图见 [`docs/screenshots/`](docs/screenshots/)：信息详情、认领登记、认领指南。

## 功能与要求对照

| 要求 | 本项目实现 |
|------|------------|
| 页面不少于 2 个 | 失物广场、信息详情、发布信息、认领 / 归还登记、认领指南、404，共 6 类页面 |
| 功能不少于 3 条 | 搜索筛选、发布信息、认领 / 归还登记、状态流转、认领记录留存、JSON API |
| 至少 1 条表单校验 | 发布和登记两处都有服务端校验：必填、长度、日期、枚举白名单、联系方式格式、学号格式等 |
| Flask + Jinja2 模板 | `render_template`、`base.html` 继承、`{% block %}`、Jinja 循环 / 条件 / 过滤器 |
| 数据存 JSON | `data/items.json` 存信息，`data/claims.json` 存登记记录，读写函数仿照参考项目 |

## 快速开始

环境要求：Python 3.9+（已在 Python 3.14 + Flask 3.1.3 下测试）。

```powershell
# 在项目目录 D:\失物招领 下执行
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

然后打开 <http://127.0.0.1:5000>。

如果已经在系统 Python 中安装过 Flask，也可以直接：

```powershell
pip install -r requirements.txt
python app.py
```

可选环境变量：

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `SECRET_KEY` | 课堂演示用默认值 | `flash` 消息签名密钥，正式部署请改掉 |
| `PORT` | `5000` | 本地端口，例如 `$env:PORT=5001; python app.py` |
| `FLASK_DEBUG` | `1` | 设为 `0` 可关闭调试模式 |

## 在 PyCharm 中运行

项目根目录已经包含 PyCharm 生成的 `.idea` 运行配置；本机的 `.venv` 中也已安装 Flask 3.1.3。按下面的步骤即可运行：

1. 用 PyCharm 打开目录 `D:\失物招领`（**File → Open**，选中整个文件夹，而不是只打开 `app.py`）。
2. 检查解释器：**Settings → Project: 失物招领 → Python Interpreter**，选择 `D:\失物招领\.venv\Scripts\python.exe`。如果显示 `No Python interpreter configured`，点 **Add Interpreter → Add Local Interpreter**，选择该虚拟环境或新建一个。
3. 安装依赖：打开 PyCharm 底部 **Terminal**，执行：

   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

   也可以在 `requirements.txt` 的编辑器提示中点击 **Install requirements**。如果启动时报
   `ModuleNotFoundError: No module named 'flask'`，就是这一步还没有做。
4. 运行：在项目树中右键 `app.py`，选择 **Run 'app'**；或打开 `app.py`，点击右上角绿色三角形。运行配置名称为“失物招领”，脚本为 `app.py`。
5. 控制台出现 `Running on http://127.0.0.1:5000` 后，点击链接或手动打开该地址。

常见问题：

- 如果提示 5000 端口被占用，在 **Run → Edit Configurations** 的环境变量中添加 `FLASK_DEBUG=0`、`PORT=5001`，然后重新运行。
- 如果刚安装完依赖但仍报找不到 Flask，先停止当前运行，确认解释器是 `.venv`，再重新运行；必要时重启 PyCharm。
- 如果仍然无法启动，请把 PyCharm 底部 **Run** 面板中的完整报错信息保存下来发给我，并确认没有打开成其他目录的项目。

## 页面与路由

| 路由 | 方法 | 页面 / 作用 |
|------|------|-------------|
| `/` | GET | 失物广场：统计概览、关键词搜索、类型 / 分类 / 状态筛选、信息卡片 |
| `/item/<int:item_id>` | GET | 信息详情：物品描述、发布者联系方式、认领按钮 / 已完成登记信息 |
| `/publish` | GET / POST | 发布信息：GET 显示表单，POST 校验并保存 |
| `/claim/<int:item_id>` | GET / POST | 认领 / 归还登记：GET 显示表单，POST 校验并更新状态 |
| `/guide` | GET | 认领指南：四步流程、发布建议、线下交接安全提示 |
| `/api/items` | GET | JSON 列表接口，支持与首页相同的筛选参数 |
| `/api/items/<int:item_id>` | GET | JSON 单条接口，不存在时返回 404 |
| 其他不存在地址 | — | 自定义 404 页面 |

## 核心流程

1. **发布**：在 `/publish` 选择「我捡到了东西」或「我丢了东西」，填写物品名称、分类、地点、日期、描述和联系方式。服务端校验通过后写入 `data/items.json`，状态为 `open`。
2. **浏览**：首页按发布时间倒序展示。关键词会匹配标题、描述、地点、分类和发布者称呼；类型、分类、状态可以组合筛选。
3. **登记**：在详情页点击「我要认领」（拾物招领）或「我捡到了」（寻物启事），填写称呼、学号 / 工号、联系方式和物品特征 / 归还线索。校验通过后：
   - 信息状态由 `open` 变为 `claimed`；
   - 物品信息上记录登记人称呼、联系方式和登记时间；
   - 同时追加一条记录到 `data/claims.json`，保留完整学号和登记依据；
   - 详情页展示登记人与发布者双方的联系方式，方便完成线下交接。
4. **防止重复登记**：信息一旦被登记为 `claimed`，再次访问 `/claim/<id>` 会提示“已经完成登记”，不会产生第二条记录。保存时使用进程内锁，避免同一进程内并发提交互相覆盖。
5. **查看结果**：首页筛选「已完成」可以看到已认领 / 已找回的信息；`/api/items?status=claimed` 返回 JSON 数据。

> 这是没有登录系统的课堂项目：登记提交后会立即完成状态流转，且联系方式会公开展示。真实场景建议增加账号、审核、管理后台和更严格的隐私控制。

## 表单校验

发布和登记表单都带 `novalidate`，由服务端统一校验并在页面上返回具体错误，便于课堂演示服务端校验（即使绕过浏览器也能拦住非法提交）。模板中仍保留 `required`、`maxlength` 等语义属性。

### 发布信息

| 字段 | 规则 |
|------|------|
| 信息类型 `type` | 只能是 `found`（拾物招领）或 `lost`（寻物启事） |
| 物品名称 `title` | 必填，2–50 个字符 |
| 物品分类 `category` | 必须在预设分类中：证件卡类、电子产品、书籍资料、衣物配饰、钥匙、其他 |
| 地点 `location` | 必填，2–60 个字符 |
| 日期 `event_date` | 必须是 `YYYY-MM-DD` 格式，且不能晚于今天 |
| 物品描述 `description` | 必填，10–500 个字符 |
| 发布者称呼 `publisher_name` | 必填，2–20 个字符 |
| 联系方式类型 `contact_type` | 只能是 `phone` / `wechat` / `email` |
| 联系方式 `contact` | 手机号：`1[3-9]` 开头的 11 位数字；微信号：字母开头、6–20 位；邮箱：包含 `@` 和域名后缀 |

### 认领 / 归还登记

| 字段 | 规则 |
|------|------|
| 称呼 `claimant_name` | 必填，2–20 个字符 |
| 学号 / 工号 `student_id` | 必填，6–20 位字母或数字（不公开展示） |
| 联系方式类型 / 联系方式 | 同发布表单 |
| 物品特征 / 归还线索 `proof` | 必填，10–300 个字符 |

## 数据文件

`data/items.json` 是信息列表，一个示例如下：

```json
{
  "id": 3,
  "type": "found",
  "title": "操场看台拾到一条深蓝色围巾",
  "category": "衣物配饰",
  "location": "东操场看台第三排",
  "event_date": "2026-12-15",
  "description": "运动会彩排结束后……",
  "publisher_name": "陈同学",
  "contact_type": "phone",
  "contact": "13800138000",
  "status": "claimed",
  "created_at": "2026-12-15 20:30",
  "claimed_at": "2026-12-16 09:12",
  "claim_id": 1,
  "claimed_by_name": "林同学",
  "claimed_contact_type": "wechat",
  "claimed_contact": "lin_demo_2026"
}
```

`data/claims.json` 保存每次登记的完整记录：

```json
{
  "id": 1,
  "item_id": 3,
  "claimant_name": "林同学",
  "student_id": "2026010421",
  "contact_type": "wechat",
  "contact": "lin_demo_2026",
  "proof": "围巾末端绣着白色字母 L……",
  "created_at": "2026-12-16 09:12",
  "status": "submitted"
}
```

说明：

- `type`：`found` = 拾物招领，`lost` = 寻物启事。
- `status`：`open` = 待认领 / 寻找中，`claimed` = 已认领 / 已找回；页面会根据类型显示不同状态文字。
- `contact_type`：`phone` / `wechat` / `email`。
- 两个 JSON 文件写入时都先写同目录临时文件，再用 `os.replace` 原子替换，避免写到一半损坏原文件。读写逻辑集中在 `app.py` 的 `load_json` / `save_json` 中。
- 测试和实际运行都不会自动改写示例数据，只有你在页面上发布 / 登记时才会改变；如演示前想恢复初始状态，请提前备份 `data/` 下的两个文件。

## 项目结构

```text
失物招领/
├── app.py                     # Flask 主程序：数据读写、校验、路由、API、404
├── requirements.txt
├── README.md
├── .gitignore
├── data/
│   ├── items.json             # 失物 / 拾物信息（含 6 条示例）
│   └── claims.json            # 认领 / 归还登记记录（含 2 条示例）
├── docs/
│   └── screenshots/           # 首页、详情、发布、登记、指南的页面截图
├── static/
│   ├── css/style.css          # 全站样式与响应式布局
│   ├── js/app.js              # 字数统计、联系方式输入提示、类型卡片选中态
│   └── favicon.svg
├── templates/
│   ├── base.html              # 母版：导航、flash、页脚、静态资源
│   ├── index.html             # 失物广场
│   ├── detail.html            # 信息详情与操作侧栏
│   ├── publish.html           # 发布表单
│   ├── claim.html             # 认领 / 归还登记表单
│   ├── guide.html             # 认领指南
│   └── 404.html               # 自定义 404
└── tests/
    └── test_app.py            # unittest 自动化测试
```

## 自动化测试

```powershell
python -m unittest discover -s tests -v
```

当前共 15 项测试，覆盖：

- 首页展示、关键词搜索、组合筛选、空结果；
- 发布成功、必填 / 长度 / 日期校验、篡改枚举值、联系方式格式校验；
- 认领登记成功、状态更新、`claims.json` 追加记录、重复登记拦截、登记表单校验；
- 详情页、认领指南、404、JSON 列表 / 单条接口与筛选。

测试会把 `data/` 下的示例文件复制到项目根目录下的 `.test-data-*` 临时目录中操作，结束后自动删除，不会改动正式数据。`setUp` 使用普通 `os.makedirs` 而不是 `tempfile`，以兼容部分 Windows 受限环境。

## 课堂演示建议

1. 打开首页，搜索「图书馆」或筛选「寻物启事 + 进行中」，展示 Jinja 循环、条件和查询参数。
2. 打开发布页，故意不填、填 1 个字的标题、明天日期、错误手机号，展示 `validate_publish` 的服务端错误提示和表单回填。
3. 正常发布一条信息，跳转到详情页，观察 `items.json` 中新增的记录。
4. 对一条 `open` 的信息提交认领 / 归还登记，观察状态变为 `claimed`、详情页出现登记人信息；再访问一次登记地址，展示重复登记拦截。
5. 打开 `/api/items?type=found&status=open`，对比网页与 JSON 数据格式。
6. 运行自动化测试，展示校验和流程都可以重复验证。

## 已知限制与扩展方向

- 没有账号登录和权限系统，任何访问者都可以发布、登记；登记即完成状态流转，没有“发布者确认”环节。
- 没有 CSRF 防护、图片上传、分页、后台管理和消息通知；`JSON` 文件存储适合课程演示和小规模使用。
- 数据锁只在单个 Python 进程内生效；多进程部署时应换成 SQLite / PostgreSQL 等数据库，并使用事务和唯一约束。
- 可扩展方向：发布者管理码 / 登录、认领审核、站内通知、图片上传、SQLite 存储、Flask-WTF 表单和 CSRF、管理后台。

## 与参考项目的关系

`DemoCodes.zip` 中的 `demo_cuc_events` 使用 `app.py + data/*.json + templates/base.html + flash + 自定义 404 + /api/events`。本项目沿用同样的组织方式，并把活动报名场景换成失物招领场景，增加了搜索筛选、发布 / 认领两类表单校验、状态流转、认领记录和更完整的页面样式。项目代码为独立实现，未直接复制参考项目中的业务数据或模板。
