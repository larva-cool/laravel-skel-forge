# laravel-skel-forge 分层与控制器边界现状说明

> 范围：仅做梳理与评审，本文件不涉及任何代码改动。
> 方法：静态阅读（本环境 `vendor/` 未安装，无法执行 `php artisan route:list`，所有端点数量为路由文件静态计数）。
> 证据约定：`文件:行号` 为仓库内相对路径。

---

## 0. 结论速览

| # | 结论 | 关键证据 |
| --- | --- | --- |
| 1 | 实际存在 **4 个 HTTP 入口 + 1 个 MCP 入口**，不是 3 个：`/admin`、`/api/v1`、`/open/*`、`web.php`（含 `/wechat/*`）、`/mcp/v1` | `bootstrap/app.php:16-34`、`routes/open.php:15-17`、`routes/web.php:11-32`、`routes/ai.php:20` |
| 2 | `Admin/` 与 `Api/` 控制器 **零跨组引用**，唯一越界在展示层：后台认证控制器复用了前台 `TokenResource` | `app/Http/Controllers/Admin/Auth/AuthController.php:15` |
| 3 | 控制器 **继承关系不对称**：`Admin/` 有专属空壳基类，`Api/` 没有，直接继承根 `Controller` | `app/Http/Controllers/Admin/Controller.php:18`、`app/Http/Controllers/Api/V1/UserController.php:11` |
| 4 | **服务层严重欠覆盖**：80 个业务控制器里只有 20 个引用 `app/Services`；另有 5 个 `app/Support/*Helper` 静态类在承担"影子服务层" | 见 §4.2、§4.3 |
| 5 | 同一业务能力存在 **3 套并行实现**：HTTP 控制器（82 文件，含 2 个基类）、后台 AI Tools（65 文件 / 9507 行）、MCP Tools（70 文件 / 4668 行） | `app/Ai/Tools/`、`app/Mcp/Tools/`、`app/Http/Controllers/` |
| 6 | **授权有 3 套机制并存**：后台 `permission:*` 中间件、前台 11 个 Policy、MCP 工具内 `forUser()` 归属过滤（0 个 Policy） | 见 §3.1、§4.4 |
| 7 | 存在把**运维操作暴露到公共 API** 的入口 | `app/Http/Controllers/Api/V1/CommonController.php:43-50`、`routes/api_v1.php:22` |

---

## 1. 入口层：路由如何装配

### 1.1 装配总表

| 入口 | 路由文件 | 注册位置 | 前缀 | 分组中间件 | 认证方式 | 端点规模 |
| --- | --- | --- | --- | --- | --- | --- |
| 后台 | `routes/admin.php` | `bootstrap/app.php:28-33`（`then()` 闭包） | `/admin` + 命名前缀 `admin.` | `web` + `RecordAuditLog` | 控制器构造器 `auth:admin` | 201 个 verb 路由 + 26 个 `apiResource`（430 行） |
| 前台 v1 | `routes/api_v1.php` | `bootstrap/app.php:21-24`（`api:` 数组） | `/api` +（文件内）`/v1` + 命名前缀 `api.v1.` | 默认 `api` 组（含 `statefulApi`、`throttleApi`） | 控制器构造器 `auth:sanctum` | 68 个 verb 路由（67 命名 + 1 未命名）+ 5 个 `apiResource`（214 行） |
| 开放平台 | `routes/open.php` | `bootstrap/app.php:17-20`（并入 `web:` 数组） | `/open` + 命名前缀 `open.v1.` | `web` | 控制器构造器 `auth:open` + `abilities:open` | 1 |
| Web / 微信 | `routes/web.php` | `bootstrap/app.php:17-20` | 无 / `/wechat` | `web` | 无（`WechatController` 自行验签） | 11 |
| MCP | `routes/ai.php` | **未在 `bootstrap/app.php` 注册**，仓库内无任何引用点；按 `laravel/ai` 包约定自动加载（`vendor/` 缺失，无法最终确认） | `/mcp/v1` | 路由级 `auth:sanctum` | Sanctum 个人访问令牌 | 1 个 Server（`ApiServer`），挂载 70 个 Tool |

补充事实：

- `bootstrap/app.php:23` 的 `routes/api_v2.php` 被注释，v2 仅有占位。
- `bootstrap/app.php:36` `$middleware->statefulApi()`、`config/sanctum.php:40` `'guard' => ['web']`：`/api/*` 除了 Bearer Token，还接受 `web` 会话认证；而 `/admin/*` 同时又跑在 `web` 中间件组上，形成"后台会话 + Sanctum 令牌"双通道。
- `bootstrap/app.php:49-54` 把 `/admin/*`、`/api/*`、`/open/*`、`/mcp/*` 全部加入 CSRF 例外。
- 后台路由组本身**不含任何认证中间件**，安全性完全依赖"每个控制器构造函数都记得写 `$this->middleware('auth:admin')`"。当前 51 个后台控制器逐个核查**均已覆盖**，属于"约定正确但缺少结构保障"。

### 1.2 `/admin` 路由组织

`routes/admin.php` 结构为"静态段优先、`{id}` 段后置"的手写顺序（如 `routes/admin.php:206-222` 定时任务、`232-236` 邀请记录），分组命名风格不统一：

- 部分分组显式声明 `'as'` 前缀：`routes/admin.php:23`（roles）、`58`（notifications）、`84`（users）、`108`（wallet）、`134`（settings）、`179`（monitor）、`239`（queue）、`277`（chat）、`303`（comments）、`396`（user-segments）等。
- 部分分组只给 `prefix` 不给 `as`：`routes/admin.php:12`（auth）、`70`（admins）、`156`（uploader）、`165`（attachments）、`194`（debug）、`225`（audit-logs）、`414`（identity-verifications）、`423`（open-accounts）。
- 全部 201 个 verb 路由均有 `->name()`，命名覆盖率 100%。

### 1.3 `/api/v1` 路由组织

单文件、单层 `Route::group(['prefix' => 'v1'])`（`routes/api_v1.php:17`），内部按业务段落用注释切分，**没有区分"公开段/登录段"两个中间件组**，认证全部下移到控制器构造函数：

- 公开段（无认证）：`routes/api_v1.php:21-32`（common）、`37-41`（register）、`46-56`（auth，登录类除外）、`61-63`（apps）、`101-114`（banners / announcements / agreements）；对应控制器 `V1/CommonController`、`V1/RegisterController`、`V1/BannerController`、`V1/AnnouncementController`、`V1/AgreementController`、`V1/AppController` 均为 NO-AUTH。
- 登录段：`routes/api_v1.php:68-99`（评论/收藏/点赞/关注/访问/邀请）、`119-203`（任务、user 全域、wallet、实名）、`208-213`（上传）。

---

## 2. `app/Http/Controllers` 分组与规模

```
app/Http/Controllers/
├── Controller.php                    根基类（AuthorizesRequests + ValidatesRequests）
├── CallbackController.php            空类，无任何路由引用（死代码）
├── MainController.php                web 首页 / redirect
├── WechatController.php              微信公众号（196 行，依赖 WechatService）
├── Admin/                            51 个业务控制器 + 1 个基类，13 个子目录
│   ├── Ai(3) App(2) Auth(1) Automation(3) Content(3) Monitor(5) Open(1)
│   ├── Operation(7) Segment(2) Storage(2) System(16) User(3) Wallet(3)
├── Api/V1/                           25 个控制器，3 个子目录
│   ├── 根目录 13 个（Auth/Register/User/Common/Task/Invite/Report/Uploader/Banner/Announcement/Agreement/App/Visit）
│   └── Content(4) User(4) Wallet(4)
└── Open/V1/MainController.php        开放平台示例端点
```

分组内部一致性观察：

- `Admin/System` 是"杂物间"（16 个控制器，占后台约 1/3），混合了系统配置、字典、地区、验证码、登录历史、菜单、角色、管理员、通知、审计、Dashboard、路由下发等差异极大的职责。
- `Admin/Wallet` 与 `Admin/User` 的职责互相嵌入：用户管理路由直接指向钱包控制器（`routes/admin.php:92-95` 的 `/users/{user}/wallet*` → `Admin\Wallet\WalletController`），钱包控制器又以 `User` 模型作为路由绑定对象（`app/Http/Controllers/Admin/Wallet/WalletController.php:120`、`139`、`156`、`169`）。
- `Api/V1` 根目录与子目录混用：`UserController` 在根、`User/*Controller` 在子目录；`ReportController` 在根、`User/FeedbackController` 在子目录，同类业务前后台语义不统一。

---

## 3. Admin / Api 隔离核查

### 3.1 逐项结论

| 检查项 | 结论 | 证据 |
| --- | --- | --- |
| 控制器互相引用对方控制器 | 无 | 全仓 `grep Controllers\Admin` / `Controllers\Api` 交叉检索为 0 |
| 共用基类 | Admin 有 `Admin\Controller`（空壳 `abstract class extends \App\Http\Controllers\Controller {}`）；Api 无对应基类 | `app/Http/Controllers/Admin/Controller.php:18`；`app/Http/Controllers/Api/` 下无 `Controller.php` |
| 共享 Trait（跨组） | 无跨组 Trait；但 `App\Exports\HandlesExports` 放在模块中立命名空间，实际只被 8 个后台控制器使用 | `app/Exports/HandlesExports.php`；使用方见 §4.3 |
| 跨组 Resource/Request 引用 | **1 处越界**：后台认证控制器使用前台令牌资源 | `app/Http/Controllers/Admin/Auth/AuthController.php:15` `use App\Http\Resources\Api\V1\TokenResource` |
| 反向越界（Api 用 Admin 资源） | 无 | 检索 `App\Http\Resources\Admin` in `Api/**` 为 0 |
| Requests / Resources 目录隔离 | 良好：`Requests/Admin/**`（38 个子目录）与 `Requests/Api/V1/**`（17 个子目录）物理分离；`Resources/Admin` 与 `Resources/Api/V1` 分离 | `app/Http/Requests/`、`app/Http/Resources/` |
| 控制器越界调用另一侧 Service | 不存在"另一侧专属"概念——`app/Services` 无模块前缀，Admin/Api 共同注入同一批服务（这是当前唯一有效的跨组契约） | 见 §4.2 |
| 模型跨组共用 | 后台 6 个控制器直接使用 `App\Models\User`（前台主体）；4 个共享服务反向依赖 `App\Models\Admin\Admin` | `app/Services/IdentityVerificationService.php:14`、`WithdrawService.php:18`、`RechargeService.php:14`、`ReportService.php:12` |
| 中间件 | 仅 1 个自定义 `App\Http\Middleware\RecordAuditLog`，挂在后台组 | `bootstrap/app.php:29`、`app/Http/Middleware/RecordAuditLog.php` |

### 3.2 隔离的真正风险不是"互相引用"，而是"重复实现"

`Admin/` 与 `Api/` 之间在代码层面是干净的，但**同名同义的实现被复制了两份**，且已经开始各自漂移：

| 能力 | 后台实现 | 前台实现 | 差异 |
| --- | --- | --- | --- |
| 文件/图片/视频上传 | `app/Http/Requests/Admin/Uploader/UploadRequest.php:58` | `app/Http/Requests/Api/V1/Uploader/UploadRequest.php:63` | 前台多一个 `$fileField`（`:37-41`）；图片压缩质量 **65 vs 60**（Admin `:110` / Api `:115`） |
| 上传 Token | `app/Http/Controllers/Admin/Storage/UploaderController.php:82` | `app/Http/Controllers/Api/V1/UploaderController.php:71` | 逻辑完全相同 |
| 密码登录校验 | `app/Http/Requests/Admin/Auth/PasswordLoginRequest.php` | `app/Http/Requests/Api/V1/Auth/PasswordLoginRequest.php` | 失败事件、冻结判断、密码长度上限（50）均不同 |
| 令牌签发/刷新/注销 | `app/Http/Controllers/Admin/Auth/AuthController.php:61-143` | `app/Http/Controllers/Api/V1/AuthController.php:50-191` | 各自重复 `createToken + Login 事件 + DeleteAccessTokenJob`，前台 4 个登录方法各写一遍（`:50-121`），注册另写一遍（`app/Http/Controllers/Api/V1/RegisterController.php:69-84`、`98-113`） |

统计：`Requests` 下 Admin 与 Api **8 组同名文件**（`AppleLoginRequest / FileUploadRequest / ImageUploadRequest / PasswordLoginRequest / UploadRequest / UploadTokenRequest / VideoUploadRequest / WechatMpLoginRequest`），`Controllers` 下 **9 组同名类**（Agreement / Announcement / Auth / Banner / Common / Report / Task / Uploader / User）。

---

## 4. 控制器 → Services / Mcp / Model 调用链

### 4.0 前置事实：不存在 Repository 层

- 全仓无 `app/Repositories`、无 `app/Repository`、无任何 `*Repository.php`：
  `find app -type d -name "Repository*"` 与 `find app -name "*Repository.php"` 均为空。
- `app/Contracts/` 只有 3 个文件（`ContentModerator.php`、`IdentityVerifiable.php`、`ModerationResult.php`），均为 AI/业务契约，不是数据访问契约。
- 数据访问的实现方式是 **Eloquent 查询构造器直接写在控制器里**：82 个控制器文件中 66 个 `use App\Models`（Admin 44 / Api 22），例如 `Admin/User/UserController.php:56-124`（8 段筛选条件内联）、`Admin/Open/OpenAccountController.php:44-80`。
- 少数已抽出查询对象的位置：`Admin/Content/ReportController.php:45-48`（`ReportService::listQuery()`）、`Admin/Wallet/WithdrawController.php:52-56`（`Withdraw::query()->filter(...)` 复用模型 scope）。

结论：本项目的"数据层"就是 Model（含 `filter()` scope 与领域方法），Service 在有的事务编排中充当事实上的仓储边界；**不存在独立的 Repository 抽象**，因此"控制器绕过 Repository 直连 Model"不是越界，而是当前唯一范式。真正的越界在 §4.3 的 D2/D3/D4/D5。

### 4.1 链路形态（5 种并存）

```
① Controller ─────────────────────────────► Model（查询/写入/领域方法）
② Controller ──► Service ────────────────► Model / Support Helper
③ Controller ──► Support\*Helper（静态）► Model
④ Controller ──► 框架内部仓库（Horizon / Pulse / Telescope）
⑤ Controller ──► Ai\Agents（SSE 流）──► Ai\Tools ──► Model / Service
```

各形态代表与占比：

| 形态 | 代表 | 规模证据 |
| --- | --- | --- |
| ① 直接操作 Model | `app/Http/Controllers/Api/V1/UserController.php:143-195`、`Admin/User/UserController.php:56-124` | Api 22 个控制器、Admin 44 个控制器 `use App\Models` |
| ② Service 编排 | `Api/V1/TaskController.php:27-42`、`Admin/Wallet/WithdrawController.php:39-45` | 仅 20 个控制器引用 Service |
| ③ 静态 Helper | `Admin/User/UserController.php:270-284`、`Admin/Wallet/WalletController.php:176-179` | 文件级引用：`PointHelper` 5、`CoinHelper` 4、`WalletHelper` 3、`UserHelper` 3 |
| ④ 框架内部 | `Admin/Monitor/QueueController.php`、`MonitorController.php`、`DebugController.php` | 3 个文件合计 1260 行，`Horizon` 内部类 11 个、`Pulse`/`Reverb` 12 个、`Telescope` 7 个 |
| ⑤ AI Agent | `Admin/Ai/ChatController.php:151-228` | 65 个 `Ai/Tools` 全部直接操作 Model（21 处 `App\Models\User`），仅 7 个复用 Service |

### 4.2 服务层使用矩阵

`app/Services` 共 22 个类 / 6098 行。真实被跨模块复用的只有 4 个：

| Service | Admin | Api | MCP | Ai Tools | 其他 |
| --- | --- | --- | --- | --- | --- |
| `WithdrawService` | ✔ `Admin/Wallet/WithdrawController.php:21` | ✔ `Api/V1/Wallet/WithdrawController.php:16` | ✔ `Mcp/Tools/Wallet/CreateWithdrawTool.php:12` | ✔ `Ai/Tools/Wallet/ReviewWithdraw.php` | — |
| `RechargeService` | ✔ `Admin/Wallet/RechargeController.php:19` | ✔ `Api/V1/Wallet/RechargeController.php:16` | ✔ `Mcp/Tools/Wallet/CreateRechargeTool.php:12` | — | ✔ `Jobs/Wallet/CloseExpiredRechargesJob.php` |
| `ReportService` | ✔ `Admin/Content/ReportController.php:18` | ✔ `Api/V1/ReportController.php:14` | ✔ `Mcp/Tools/User/CreateReportTool.php:11` | ✔ `Ai/Tools/Content/HandleReport.php` | ✔ `Http/Resources/Admin/ReportStatResource.php:11`、`Exports/Admin/ReportListExport.php` |
| `IdentityVerificationService` | ✔ `Admin/User/IdentityVerificationController.php:18` | ✔ `Api/V1/User/IdentityController.php:14` | — | ✔ `Ai/Tools/Users/ReviewIdentityVerification.php` | — |

只在单侧使用的服务：`ContentAssistService`（5 个后台控制器）、`KnowledgeService`、`SegmentService`、`AttachmentService`、`SensitiveWordService`、`MailCaptchaService`、`SmsCaptchaService`（后两者经前台 `CommonController:104/114` 静态 `make()` 调用）、`TaskService`（前台 + MCP）、`AutomationEngineService`、`WechatService`、`WechatMiniService`、`SettingManagerService`。

结论：**`app/Services` 是"少数派路径"**。后台 51 个控制器中 38 个完全不接触 Service（仅 13 个注入服务），业务编排落在控制器或模型里。

### 4.3 分层被打穿的具体位置

| # | 打穿点 | 证据 | 说明 |
| --- | --- | --- | --- |
| D1 | 公共 API 暴露运维动作 | `routes/api_v1.php:22` → `app/Http/Controllers/Api/V1/CommonController.php:43-50` | `/api/v1/common/fpm` 无认证，仅 `throttle:5,1`，直接 `opcache_reset()` |
| D2 | 控制器执行全局基础设施操作 | `app/Http/Controllers/Admin/System/MainController.php:60-80` | `Cache::flush()` 在控制器内，`clearCache` 属运维域 |
| D3 | 控制器充当第三方监控面板的"手工代理层" | `Admin/Monitor/QueueController.php:52-68`、`:436-461`；`MonitorController.php:470`；`DebugController.php:38-55` | 用 `app(...)` 服务定位器直接取 Horizon/Telescope/Pulse 内部类型，1260 行无领域抽象，厂商升级即破坏 |
| D4 | Resource 反向依赖 Service 做聚合 | `app/Http/Resources/Admin/ReportStatResource.php:44-47`（静态 `makeStats()` 调 `ReportService::stats()`）；`app/Http/Resources/Admin/AttachmentResource.php:46`、`:75` | 展示层持有业务查询入口，`Admin/Content/ReportController.php:54-57` 用 `new ReportStatResource(ReportStatResource::makeStats())` 绕一圈 |
| D5 | Request 层写业务状态 | `app/Http/Requests/Api/V1/Content/Comment/StoreCommentRequest.php:64-82`；`app/Http/Requests/Api/V1/User/Feedback/FeedbackStoreRequest.php:81-99`；`app/Http/Requests/Api/V1/User/ModifyProfileRequest.php:72` | `passedValidation()` 里做敏感词过滤、命中计数写库、审核状态决策 |
| D6 | 控制器用静态 Helper 直接改资金/积分/金币 | `Admin/Wallet/WalletController.php:169-186`；`Admin/User/UserController.php:261-291` | 与 `WithdrawService`/`RechargeService` 同域（`Services/WithdrawService.php:90,149,181,216`）但走不同写入口 |
| D7 | 控制器承载流式协议与运行时限 | `Admin/Ai/ChatController.php:151-228` | `ignore_user_abort/set_time_limit` 在 6 处控制器出现（Chat `:156`、`:201`、Banner `:48`、`:60`、Comment `:131`、Report `:77`），属于运行时策略散落 |
| D8 | 控制器做轻量统计聚合 | `Admin/Wallet/WalletController.php:86-115`、`Admin/Wallet/WithdrawController.php:72-94`、`Admin/System/DashboardController.php:66-93` | 资金/用户统计各自在控制器内拼 SQL；`UserStatsService` 已有 `calculate()`（`app/Services/UserStatsService.php:93`）却未被 Dashboard 使用（`DashboardController.php:102` 改为自己查 `UserStat`，`:117` 再回退实时聚合） |

### 4.4 MCP 层的依赖方向问题

- MCP Tools **复用前台展示层**：70 个工具中 47 个 `use App\Http\Resources\Api\V1\*`（示例 `app/Mcp/Tools/User/Address/ListAddressesTool.php:10`、`:43-47`）。即 `Mcp → Api.Presentation`，与项目"模块间不共享响应模型"的约定方向相反。
- MCP Tools **不复用前台校验层**：0 个工具引用 `App\Http\Requests\Api\*`，校验规则在 `schema()` 与 `handle()` 的 `$request->validate()` 里各写一遍（示例 `app/Mcp/Tools/Content/CreateCommentTool.php:38-45` 对比 `app/Http/Requests/Api/V1/Content/Comment/StoreCommentRequest.php:46-57`）。
- **业务规则在第三个入口被重写**：敏感词"过滤 + 命中计数 + 待审状态"逻辑同时存在于
  `app/Http/Requests/Api/V1/Content/Comment/StoreCommentRequest.php:64-82`、
  `app/Http/Requests/Api/V1/User/Feedback/FeedbackStoreRequest.php:81-99`、
  `app/Mcp/Tools/Content/CreateCommentTool.php:47-60`、
  `app/Mcp/Tools/User/CreateFeedbackTool.php:57`、
  `app/Mcp/Tools/User/UpdateProfileTool.php:52`、
  `app/Rules/SensitiveTextRule.php:50`。
- **授权机制在 MCP 缺失**：全仓 11 个 Policy（`app/Policies/`）中 0 个被 MCP 使用；MCP 改用 `Address::forUser($request->user()->id)`（`app/Mcp/Tools/User/Address/GetAddressTool.php:44`、`DeleteAddressTool.php:39-41`）做归属过滤。当前效果等价，但两套授权事实源会随规则演进分叉。

---

## 5. 模块边界模糊点与技术债（按影响面排序）

排序依据：影响面（跨入口 / 跨仓库契约 / 安全）> 扩散成本（新建一个能力需要改几处）> 可验证性（测试能否兜住）。

### P0 — 跨入口契约级，直接影响后续所有排期

**T1｜同一能力三套实现，新增功能要写三遍**
- 证据：`app/Http/Controllers`（51+25）、`app/Ai/Tools`（65 文件 / 9507 行）、`app/Mcp/Tools`（70 文件 / 4668 行）。
- 影响：任何业务规则变更（如提现额度、评论审核）在三处独立落地；已出现漂移（§3.2 上传质量 65/60，§4.4 敏感词重复 6 处）。
- 现状可用点：`WithdrawService`/`RechargeService`/`ReportService`/`IdentityVerificationService` 已是事实上的跨入口契约（§4.2），是唯一可作模板的位置。

**T2｜MCP 依赖前台展示层（`Mcp → Api.V1.Resources`）**
- 证据：47/70 个工具引用 `App\Http\Resources\Api\V1\*`；`app/Mcp/Tools/User/Address/ListAddressesTool.php:10`。
- 影响：前台 Resource 字段调整会静默改变 MCP 返回结构（AI 客户端契约），而 MCP 侧仅 1 个测试（`tests/Feature/Mcp/ApiServerTest.php`）。

**T3｜运维/系统动作暴露在公共入口**
- 证据：`/api/v1/common/fpm`（`routes/api_v1.php:22`、`Api/V1/CommonController.php:43-50`）。
- 影响：无认证、可被外部触发 `opcache_reset()`，属安全与稳定性风险。

### P1 — 分层职责错位，改造会连锁但边界清晰

**T4｜服务层覆盖不足 + 静态 Helper 成为影子服务层**
- 证据：80 控制器仅 20 个用 Service；`app/Support/{WalletHelper,PointHelper,CoinHelper,UserHelper}.php` 共 15 处引用，其中 2 处在后台控制器里直接改余额/积分/金币（`Admin/Wallet/WalletController.php:169-186`、`Admin/User/UserController.php:261-291`）。
- 影响：没有事务边界与审计的统一入口；后台"调整余额"既走 Helper 又有 Service，后续接入风控/流水对账时无单一改造点。

**T5｜展示层与请求层承载业务**
- 证据：§4.3 D4（Resource 调 Service）、D5（Request `passedValidation` 写库）。
- 影响：`Resource` 无法脱离容器单测；`Request` 里的写操作在非 HTTP 场景（MCP/AI/队列）不可复用，正是 T1 的成因之一。

**T6｜Admin/Api 复制粘贴的认证与上传实现**
- 证据：§3.2 表格；令牌签发逻辑 6 处重复（Api Auth `:50-121`、Register `:69-113`、Admin Auth `:61-88`）。
- 影响：改一次令牌策略（过期、abilities、审计事件）需改 6 处，且已出现行为差异。

**T7｜服务"建了没人用"，形成双份实现**
- 证据：`app/Services/InviteService.php:85`（`hasInviter`）、`:97`（`getInviteeRecords`）无人调用，前台 `Api/V1/InviteController.php:34-71` 自己写了两段等价查询；`app/Services/UserStatsService.php:93`（`calculate`）只被 `Jobs/User/StatUserJob.php` 与 `Console/Commands/UserStatsCommand.php` 使用，`Admin/System/DashboardController.php:102-118` 另写一套读取+回退聚合。
- 影响："到底该走 Service 还是走 Model"没有统一答案，新人按就近原则复制，继续放大 T1。

**T8｜监控控制器直连厂商内部契约**
- 证据：`Admin/Monitor/QueueController.php`（509 行，`Laravel\Horizon\*` 11 个内部类 + `app()` 定位）、`MonitorController.php`（521 行，`Laravel\Pulse\Facades\Pulse` 及 12 个 Pulse/Reverb 类）、`DebugController.php`（230 行，`Laravel\Telescope\Contracts\*` 7 个）。
- 影响：Horizon/Pulse/Telescope 大版本升级将同时打断 3 个控制器；现有测试只覆盖 `MonitorController`/`DebugController`/`ScheduleController` 的端点级契约（`tests/Feature/Admin/Monitor/`），**行数最大的 `QueueController`（509 行）没有任何对应测试**。

### P2 — 局部、可独立修

**T9｜路由绑定未使用作用域，控制器内手写 6 次相同查询**
- 证据：`routes/admin.php:34-43`（`/apps/{app}/versions/{version}` 无 `scopeBindings`）；`Admin/App/AppVersionController.php:67-71`、`77-79`、`89-91`、`105-107`、`116-118`、`132-134` 重复 `AppVersion::query()->where('app_release_id', $app)->findOrFail($version)`。
- 附带：`Admin/App/AppVersionController.php:58` 的 `$appRelease` 赋值后从未使用。

**T10｜命名空间与基类不对称**
- 证据：`Admin/Controller.php:18` 为空壳；`Api/` 无基类；`app/Http/Controllers/CallbackController.php:15` 为无路由引用的空类。

**T11｜`routes/ai.php` 未在启动配置中显式注册**
- 证据：`bootstrap/app.php:16-34` 只注册 web/open/api/commands/channels/admin；全仓无 `routes/ai.php` 引用（仅 `routes/ai.php:20` 自身 `Mcp::web`）。
- 影响：入口存在性依赖第三方包自动发现，`vendor/` 重装或包升级可能静默丢失 `/mcp/v1`。

**T12｜MCP / AI 工具层测试缺口**
- 证据：`tests/Feature/Mcp` 仅 1 个文件；`tests/Feature/Admin` 55、`Feature/Api` 22、`Unit/Models` 27、`Unit/Services` 12。
- 影响：T1/T2 的任何收敛动作都缺少回归网。

**T13｜`Admin/System` 职责过载**
- 证据：16 个控制器（`app/Http/Controllers/Admin/System/`），覆盖 settings / dict / area / phone-code / mail-code / wechat / menu / role / admin / audit-log / login-history / notification / dashboard / common / main。
- 影响：任何"系统设置"改造都要在这个目录里做增量，边界会继续扩大。

---

## 6. 改造排期用边界问题清单

> 用于后续排期直接引用。字段：ID｜问题｜证据｜影响面｜建议动作（不改大结构）｜涉及仓库｜优先级｜前置依赖｜验收点。

| ID | 问题 | 关键证据 | 影响面 | 建议动作 | 涉及仓库 | 优先级 | 前置 | 验收点 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B-01 | 公共 API 暴露 `opcache_reset` | `routes/api_v1.php:22`；`Api/V1/CommonController.php:43-50` | 安全/稳定性，全部前台用户 | 从 `api_v1.php` 移除该路由，如需保留则迁到 `/admin` 并加 `permission:system.cache` | forge、admin（若前端有调用） | P0 | 无 | `php artisan route:list --path=api/v1/common` 不含 `fpm`；admin 前端无残留调用 |
| B-02 | 敏感词管线 6 处重复 | `StoreCommentRequest.php:64-82`、`FeedbackStoreRequest.php:81-99`、`CreateCommentTool.php:47-60`、`CreateFeedbackTool.php:57`、`UpdateProfileTool.php:52`、`SensitiveTextRule.php:50` | 内容安全规则，三入口一致性 | 抽出 `Services\Content\ModerationPipeline`（输入文本→filtered+level+hits），Request / MCP Tool / Rule 全部改为调用它 | forge | P0 | 无 | 三入口同一输入返回同一 `status`；`tests/Unit/Services` 新增用例覆盖 |
| B-03 | MCP 复用 `Api\V1\Resources` | 47/70 工具；`ListAddressesTool.php:10` | MCP 返回契约与前台耦合 | 新增 `app/Mcp/Resources/*`（或 `app/Api/Serializers`），MCP 只依赖自有输出模型；先在地址域试点 | forge | P0 | 无 | MCP 快照测试通过；`grep -r "Resources\\\\Api" app/Mcp` 逐步归零 |
| B-04 | MCP 无 Policy，改用 `forUser()` | `GetAddressTool.php:44`、`DeleteAddressTool.php:39-41`；`app/Policies` 11 个 0 引用 | 授权事实源分叉 | 定义 `app/Mcp/Concerns/AuthorizesViaPolicy`，工具改为 `$this->authorize('view', $model)`，与前台 Policy 共用 | forge | P1 | B-03 | 11 个 Policy 至少被 MCP 覆盖地址/提现/评论三类 |
| B-05 | 服务层覆盖不足 + Helper 直改资金 | `Admin/Wallet/WalletController.php:169-186`、`Admin/User/UserController.php:261-291` | 资金/积分/金币写入无统一事务与审计入口 | 新增 `WalletAdjustService`（admin 调整域），控制器改为注入调用；Helper 保留给 Service 内部使用 | forge | P0 | 无 | 后台"调整余额/积分"经 Service；相关 Feature 测试绿 |
| B-06 | 认证令牌签发 6 处重复 | `Api/V1/AuthController.php:50-121`、`Api/V1/RegisterController.php:69-113`、`Admin/Auth/AuthController.php:61-88` | 令牌策略变更成本 | 抽 `Services\Auth\TokenIssuer`（`issue($authenticatable, $name, $abilities, $ttl)`），前台/后台/注册全部改为调用；后台 `TokenResource` 改用 `Resources/Admin/TokenResource` 以消除 §3.1 越界 | forge | P1 | 无 | `Admin/Auth/AuthController.php` 不再 import `Resources\Api`；登录/刷新/注册测试绿 |
| B-07 | Admin/Api 上传 Request 复制 | `Requests/Admin/Uploader/UploadRequest.php:58` vs `Requests/Api/V1/Uploader/UploadRequest.php:63`（质量 65/60） | 上传行为不一致、双份维护 | 抽 `app/Http/Requests/Concerns/HandlesUpload` 供两侧 Request 复用，保留 `$fileField` 与质量参数作为可配置属性 | forge | P1 | 无 | 两侧上传返回结构一致；质量参数显式化 |
| B-08 | 服务"建了没人用" | `InviteService.php:85,97` vs `InviteController.php:34-71`；`UserStatsService.php:93` vs `DashboardController.php:102-118` | 实现分叉持续放大 | 前台邀请查询改为调 `InviteService`；Dashboard 趋势改为调 `UserStatsService` 或复用其查询构造 | forge | P1 | 无 | 对应 Feature 测试通过；Service 覆盖率提升 |
| B-09 | 监控控制器直连厂商内部 | `QueueController.php`(509)、`MonitorController.php`(521)、`DebugController.php`(230) | 升级易碎；`QueueController` 无测试 | 新增 `app/Services/Monitor/{HorizonService,PulseService,TelescopeService}`，控制器仅做参数整形与 JSON 输出；优先迁 `QueueController` 并补测试 | forge | P1 | 无 | 3 个控制器行数下降 60% 以上；新增 `QueueControllerTest` |
| B-10 | Resource 承载业务聚合 | `ReportStatResource.php:44-47`、`AttachmentResource.php:46,75` | 展示层不可脱离容器测试 | 将 `makeStats()` 下沉到 `ReportService`，控制器直接 `response()->json($service->stats())`；`AttachmentResource` 改为接收已计算的 URL | forge | P2 | B-09 之后统一处理 | Resource 内无 `app()` 调用 |
| B-11 | Request `passedValidation` 写库 | `StoreCommentRequest.php:64-82`、`FeedbackStoreRequest.php:81-99` | 规则无法在 MCP/AI 复用 | 与 B-02 合并处理：Request 只保留 `prepareForValidation` 注入字段，过滤动作交给 B-02 的 Pipeline（在控制器或 Service 调用） | forge | P2 | B-02 | Request 内无 `incrementHitCount` 类写操作 |
| B-12 | 路由未用作用域绑定 | `routes/admin.php:34-43`；`AppVersionController.php:67-134` 6 处重复查询 | 控制器冗余、越权取数风险 | 路由加 `->scopeBindings()`，控制器改用 `AppVersion $version` 隐式绑定；删除 `:58` 无用变量 | forge | P2 | 无 | 6 处手写查询归零；版本 CRUD 测试绿 |
| B-13 | `/mcp/v1` 注册方式不显式 | `bootstrap/app.php:16-34` 未含 `routes/ai.php` | 入口可能静默丢失 | 在 `withRouting` 的 `then:` 闭包内显式 `require`（或 `Mcp::routes()`），与 `admin` 保持一致 | forge | P2 | 无 | `route:list --path=mcp` 可稳定列出 |
| B-14 | 死代码与空壳 | `CallbackController.php:15`；`AppVersionController.php:58`；`Admin/Controller.php:18` | 认知负担 | 删除 `CallbackController`；清理无用变量；`Admin\Controller` 若继续无行为，明确注释其存在理由或引入公共能力 | forge | P3 | 无 | 静态分析无未使用类/变量 |
| B-15 | 测试网缺口 | `tests/Feature/Mcp` 1 个文件 vs `Feature/Admin` 55；`Admin/Monitor` 已有 4 个测试文件但缺 `QueueController` | 收敛动作无回归保障 | 为 MCP 工具补参数校验与越权用例；补 `QueueController` 契约测试 | forge | P1 | 与 B-03/B-09 同步 | MCP 工具覆盖 ≥ 主要域；Monitor 4 模块均有测试 |

### 建议的改造批次（只看依赖顺序，不含工期）

1. **批次一（止血）**：B-01、B-05、B-15（MCP 部分）。
2. **批次二（收敛规则）**：B-02 → B-11，B-06、B-07。
3. **批次三（收敛契约）**：B-03 → B-04，B-08。
4. **批次四（收敛架构）**：B-09 → B-10，B-12、B-13、B-14。

### 跨仓库影响提示

- 批次一 B-01 若删除 `/api/v1/common/fpm`，需确认 `laravel-skel-user` 与 `laravel-skel-admin` 均无调用；`laravel-skel-admin` 的"清理缓存"应只走 `/admin/cache/clear`（`routes/admin.php:52`）。
- 批次二 B-06 若调整登录响应字段（`access_token` / `expires_in` / `user`），两个前端的登录态处理需同步；后台 `TokenResource` 换命名空间对前端不可见，但需回归 `/admin/auth/tokens`。
- 批次三 B-03 若 MCP 输出字段变更，属 AI 客户端契约变更，需要与 MCP 使用方（外部 AI 客户端）对齐发布节奏，不建议与批次二混发。

---

## 7. 附：本次核查的边界数据（可复核）

```bash
# 入口装配
sed -n '15,90p' bootstrap/app.php

# 控制器规模
find app/Http/Controllers/Admin -name '*.php' ! -name 'Controller.php' | wc -l   # 51
find app/Http/Controllers/Api   -name '*.php' | wc -l                            # 25

# 跨组引用（预期为空）
grep -rn "Controllers\\\\Admin" app/Http/Controllers/Api
grep -rn "Controllers\\\\Api"   app/Http/Controllers/Admin

# 跨模块 Resource 引用（预期仅 1 处）
grep -rn "App\\\\Http\\\\Resources\\\\Api" app/Http/Controllers/Admin

# 服务层覆盖率
grep -rln "use App\\\\Services" app/Http/Controllers | wc -l                      # 20
grep -rln "use App\\\\Models"   app/Http/Controllers | wc -l                      # 66

# MCP 对前台展示层依赖
grep -rln "App\\\\Http\\\\Resources\\\\Api" app/Mcp | wc -l                       # 47

# 三套实现的体量
find app/Ai/Tools -name '*.php' -exec wc -l {} + | tail -1                        # 9507
find app/Mcp/Tools -name '*.php' -exec wc -l {} + | tail -1                       # 4668
```
