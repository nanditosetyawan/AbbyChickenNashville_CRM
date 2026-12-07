<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/img/logo.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/img/logo_mobile.png" />
  <img src="assets/img/logo_mobile.png" alt="AbbyChicken Nashville" height="46" />
</picture>

<br />

<h1>ABBY CHICKEN NASHVILLE<br><small>CUSTOMER RELATIONSHIP</small></h1>

<p>
  <a href="README.md" title="Ganti ke Bahasa Indonesia"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/img/badges/lang-id-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/img/badges/lang-id-light.svg" /><img src="assets/img/badges/lang-id-light.svg" alt="Indonesia" width="124" height="36" /></picture></a>
  &nbsp;
  <a href="README.en.md" title="Switch to English"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/img/badges/lang-en-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/img/badges/lang-en-light.svg" /><img src="assets/img/badges/lang-en-light.svg" alt="English" width="124" height="36" /></picture></a>
  &nbsp;
  <a href="README.zh.md" title="简体中文（当前）"><img src="assets/img/badges/lang-zh-active.svg" alt="Chinese (当前)" width="124" height="36" /></a>
</p>

<p>
  基于原生 PHP 与 MySQL 构建的 AbbyChicken Nashville 餐饮 CRM Web 系统，<br />
  在同一代码库中集成员工管理后台与移动端会员门户。
</p>

<p>
  <a href="#本地安装与运行-xampp">本地安装</a> &middot;
  <a href="#数据库连接配置">数据库配置</a> &middot;
  <a href="#技术栈">技术栈</a> &middot;
  <a href="#功能与角色权限">功能与角色</a> &middot;
  <a href="#测试账号">测试账号</a> &middot;
  <a href="#常见问题排查">故障排查</a><br />
  <a href="#team">团队成员</a>
</p>

</div>

<br />

---

## 项目简介

**AbbyChicken Nashville CRM** 将会员管理、在线点餐排队、Google Maps 评价核销、客户投诉工单以及每日库存控制整合到一套无需前端构建工具的 Web 应用中。

系统包含两个独立入口：

- **员工管理后台** (`index.php`)：面向管理员（Admin）、收银员（Kasir）、投诉负责人（PIC Keluhan）和管理层（Pimpinan）。支持 KPI 指标与近 7 天趋势图表、会员增删改查及 CSV 导出、按日编号的点餐队列、评价审核发券、带图片附件的投诉工单处理、菜品库存实时切换、免费续饭自动补货倒计时、30 天未下单沉睡会员促销推送，以及内部 SOP 规范查阅。
- **会员移动端门户** (`pages/user/login.php`)：面向餐厅会员。支持在线点餐（含单品辣度选择）、积分与促销通知查询、Google Maps 评价领券、实时拍照或从相册上传投诉凭证，以及每 15 秒自动轮询免费续饭状态并在米饭备齐时触发声音提醒。

<br />

---

## 技术栈

项目可直接运行在 Apache + PHP + MySQL 环境下，不依赖 Composer、Node.js 或前端打包编译流程。

| 分层 | 技术方案 | 项目中的作用 |
| :--- | :--- | :--- |
| **后端** | 原生 PHP 7.4+ / 8.x（过程式） | 页面路由、Session 会话鉴权、CSRF 校验与 JSON 异步接口 |
| **数据库** | MySQL 5.7+ / MariaDB 10.4+ (`mysqli`) | 11 张 InnoDB 关系表 (`utf8mb4`)、预处理语句、使用 `MEDIUMBLOB` 存储投诉凭证图片 |
| **前端** | HTML5、模块化 CSS3、原生 JavaScript | 桌面端后台 (`assets/css/style.css`)、移动端会员界面 (`assets/css/member_mobile.css`)、Fetch API、WebRTC 相机、Canvas 压缩、Web Audio API |
| **图表与字体** | Chart.js 4.4.1 (CDN)、Google Fonts (`Inter`) | 仪表盘近 7 天营收与订单趋势图表 |
| **本地环境** | XAMPP (Apache + MySQL) | 放置于 `htdocs` 目录直接运行 |
| **多环境切换** | `config/database.php` 自动识别 | 自动区分本地 XAMPP 与共享主机（InfinityFree）数据库配置 |

<br />

---

## 本地安装与运行 (XAMPP)

### 环境要求

- **XAMPP**（内置 PHP 7.4 及以上、Apache、MySQL / MariaDB）
- **Git**（也可直接下载仓库 ZIP 压缩包）
- 现代浏览器（Chrome、Edge 或 Firefox）

<br />

### 第 1 步：克隆仓库到 `htdocs`

进入 XAMPP 的 `htdocs` 目录并克隆项目。目标文件夹名称可以自定义（例如 `CRM`），`includes/functions.php` 中的 `base_url()` 会自动识别目录路径。

**Windows（Command Prompt / PowerShell）：**

```powershell
cd C:\xampp\htdocs
git clone https://github.com/nanditosetyawan/AbbyChickenNashville_CRM.git CRM
```

**Linux（XAMPP）：**

```bash
cd /opt/lampp/htdocs
git clone https://github.com/nanditosetyawan/AbbyChickenNashville_CRM.git CRM
```

<br />

### 第 2 步：启动 Apache 和 MySQL

打开 **XAMPP Control Panel**，分别点击 **Apache** 和 **MySQL** 对应的 **Start** 启动服务。

<br />

### 第 3 步：创建数据库并导入 `abbychicken_crm.sql`

`abbychicken_crm.sql` 文件不包含 `CREATE DATABASE` 语句，导入前请先手动创建数据库。

**方式 A：通过 phpMyAdmin（浏览器）**

1. 访问 `http://localhost/phpmyadmin`。
2. 点击 **New**（新建），输入数据库名称 `abbychicken_crm`，排序规则选择 `utf8mb4_unicode_ci`，点击 **Create**。
3. 在左侧选中 `abbychicken_crm`，切换到 **Import**（导入）选项卡。
4. 选择文件 `C:\xampp\htdocs\CRM\abbychicken_crm.sql`，点击 **Import / Go** 执行导入。

**方式 B：通过 MySQL 命令行（Windows XAMPP）**

```powershell
C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS abbychicken_crm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
cmd /c "C:\xampp\mysql\bin\mysql.exe -u root abbychicken_crm < C:\xampp\htdocs\CRM\abbychicken_crm.sql"
```

<br />

### 第 4 步：在浏览器中打开

| 入口 | 本地访问地址 |
| :--- | :--- |
| **员工管理后台**（Admin、收银员、投诉负责人、管理层） | `http://localhost/CRM/` |
| **会员移动端门户**（Member） | `http://localhost/CRM/pages/user/login.php` |

> [!NOTE]
> 如果你克隆的目录名不是 `CRM`（例如 `AbbyChickenNashville_CRM`），只需将上方地址中的 `CRM` 替换为实际目录名，无需修改任何路径配置。

<br />

---

## 数据库连接配置

所有数据库连接参数集中在 **`config/database.php`** 中。

默认情况下，该文件会自动识别本地访问（`localhost`、`127.0.0.1`、`::1` 或 CLI），并直接套用 XAMPP 默认配置（第 11-19 行）：

```php
$is_local = in_array($_SERVER['HTTP_HOST'] ?? '', ['localhost', '127.0.0.1', '::1'], true)
            || (php_sapi_name() === 'cli');

if ($is_local) {
    define('DB_HOST', '127.0.0.1');
    define('DB_USER', 'root');
    define('DB_PASS', '');
    define('DB_NAME', 'abbychicken_crm');
}
```

如果你的本地 XAMPP 或 MySQL 环境与默认配置不同，请按以下对照表修改 `config/database.php`：

| 本地环境差异 | 需要在 `config/database.php` 中修改的位置 |
| :--- | :--- |
| **MySQL 设置了密码**（如 MAMP 密码为 `root`） | 将 `DB_PASS` 从 `''` 改为你的 MySQL 密码 |
| **MySQL 用户名不是 `root`** | 将 `DB_USER` 修改为具有该数据库访问权限的用户名 |
| **自定义了数据库名称** | 将 `DB_NAME` 修改为 phpMyAdmin 中实际创建的库名 |
| **MySQL 端口不是 `3306`**（如 `3307`） | 将 `DB_HOST` 改为 `'127.0.0.1:3307'`，或在 `mysqli_connect()` 中传入端口参数 |
| **Apache 端口不是 `80`**（如 `localhost:8080`） | 在第 11 行的 `$is_local` 数组中加入 `'localhost:8080'`，防止被误判为线上主机环境 |
| **部署到共享主机（InfinityFree / cPanel）** | 在 `else` 分支（第 21-26 行）填入主机面板提供的 `MySQL Hostname`、`Username`、`Password` 与 `Database Name` |

<br />

---

## 功能与角色权限

`pages/` 下的每个页面均通过 `includes/auth_check.php` 中的 `cek_akses()` 进行角色权限校验。

| 角色 | 可访问模块 |
| :--- | :--- |
| **Admin（管理员）** | 全部内部模块：KPI 仪表盘、会员管理（CRUD 与 CSV 导出）、在线订单、评价与优惠券、投诉工单、菜品与库存、免费续饭控制、促销公告、沉睡会员促销控制（30 天未下单）、员工管理、SOP 规章 |
| **Kasir（收银员）** | 仪表盘、在线订单（创建订单与更新排队状态）、评价与优惠券、菜品与库存（查看目录及免费续饭控制）、SOP 规章 |
| **PIC Keluhan（投诉负责人）** | 仪表盘、投诉工单（工单列表、查看含图片凭证详情、更新处理状态与解决方案）、SOP 规章 |
| **Pimpinan（管理层）** | KPI 仪表盘与经营趋势图表、SOP 规章 |
| **Member / User（会员）** | 移动端会员门户：积分与实时续饭状态页、在线点餐（可选辣度）、投诉提交与历史（支持相机拍照或相册上传）、Google Maps 评价领券 |

<br />

---

## 测试账号

导入 `abbychicken_crm.sql` 后即可直接使用以下初始账号。在登录页点击任意测试账号行可自动填充表单。

### 员工账号

| 角色 | 邮箱 | 密码 |
| :--- | :--- | :--- |
| **Admin** | `admin@abbychicken.id` | `admin123` |
| **Kasir** | `kasir@abbychicken.id` | `kasir123` |
| **PIC Keluhan** | `pic@abbychicken.id` | `pic123` |
| **Pimpinan** | `pimpinan@abbychicken.id` | `123` |

### 会员账号

| 姓名 | 邮箱 | 密码 |
| :--- | :--- | :--- |
| Wilda Ghoniyu Jannah | `wilda.ghoniyu@mail.com` | `123456` |
| Fatihah Nafis Azzahra | `fatihah.nafis@mail.com` | `123456` |
| Rangga Pratama | `rangga.pratama@mail.com` | `123456` |

<br />

---

## 项目结构与技术参考

<details>
<summary>展开查看目录结构、11 张数据表及 AJAX API 接口</summary>

<br />

### 目录结构

```text
CRM/
├── abbychicken_crm.sql          # 完整建表脚本（11 张表）与初始测试数据
├── index.php                    # 员工登录入口
├── logout.php                   # 退出登录并清除会话
├── config/
│   └── database.php             # mysqli 数据库连接（自动区分本地与主机）
├── includes/
│   ├── auth_check.php           # 登录校验与角色菜单映射
│   ├── functions.php            # 转义、CSRF、格式化、base_url() 与续饭工具函数
│   ├── header.php               # 桌面端后台布局与移动端会员框架
│   ├── footer.php               # 页脚、会员通知弹窗、Chart.js 与续饭轮询脚本
│   └── refill_card.php          # 免费续饭开关与自动补货计时器组件
├── api/
│   ├── get_refill_status.php    # GET 获取续饭状态并触发到期自动补货
│   ├── update_refill.php        # POST 更新续饭状态与计时器（Admin / Kasir）
│   ├── update_status.php        # POST 实时切换菜品库存状态（Admin）
│   └── notifikasi_member.php    # POST 标记会员促销通知为已读
├── assets/
│   ├── css/                     # style.css（员工端）与 member_mobile.css（会员端）
│   ├── js/                      # main.js、dashboard.js、menu.js、orders.js、refill_*.js
│   ├── img/                     # logo、badges/（语言按钮）、team/（团队海报）
│   └── sound_refill_ready.wav   # 续饭备齐提示音音频文件
└── pages/
    ├── dashboard/               # KPI 仪表盘与近 7 天趋势图
    ├── membership/              # 会员管理、消费记录与 CSV 导出
    ├── orders/                  # 订单队列、代客下单与订单小票详情
    ├── menu/                    # 菜品库存目录与续饭控制
    ├── voucher/                 # 优惠券管理与评价领券审核
    ├── complaints/              # 投诉工单、详情页与 MEDIUMBLOB 图片输出接口
    ├── promo/                   # 促销公告与 30 天沉睡会员促销控制
    ├── pegawai/                 # 员工账号管理（仅 Admin）
    ├── aturan/                  # 内部 SOP 与操作规范页面
    └── user/                    # 会员移动端门户（登录、首页、点餐、投诉、评价）
```

### 数据表列表 (`abbychicken_crm.sql`)

`member`、`pegawai`、`menu`、`pemesanan`、`detail_pesanan`、`voucher`、`klaim_review`、`tiket`、`pengumuman`、`notifikasi_promo`、`pengaturan`。

### AJAX 接口 (`api/`)

| 接口路径 | 请求方式 | 权限 | 说明 |
| :--- | :--- | :--- | :--- |
| `api/get_refill_status.php` | `GET` | 公开 / 会员 | 获取当前续饭状态；若倒计时结束则自动恢复为 `ready` |
| `api/update_refill.php` | `POST` | Admin、Kasir | 切换 `ready` / `habis` 状态并设定自动补货倒计时 |
| `api/update_status.php` | `POST` | Admin | 无需刷新页面即可切换菜品库存状态 |
| `api/notifikasi_member.php` | `POST` | Member / User | 将单条或全部会员促销通知标记为已读 |

</details>

<br />

---

## 常见问题排查

| 报错或现象 | 常见原因 | 解决方法 |
| :--- | :--- | :--- |
| **数据库连接失败：`Unknown database 'abbychicken_crm'`** | 导入 SQL 前尚未创建数据库 | 先在 phpMyAdmin 中新建 `abbychicken_crm`，再重新导入 `abbychicken_crm.sql` |
| **数据库连接失败：`Access denied for user 'root'`** | 本地 MySQL 设置了密码或使用其他账号 | 在 `config/database.php` 的 `$is_local` 分支中修改 `DB_USER` 和 `DB_PASS` |
| **本地访问时尝试连接 `*.infinityfree.com`** | 本地 Apache 使用了非 80 端口（如 `localhost:8080`），导致 `$is_local` 判断为 `false` | 在 `config/database.php` 第 11 行的 `$is_local` 数组中添加 `'localhost:8080'` |
| **连接 `127.0.0.1` 出现 `Connection refused`** | XAMPP 中的 MySQL 未启动，或运行在非 `3306` 端口（如 `3307`） | 在 XAMPP Control Panel 启动 MySQL；若更改了端口，请同步更新 `config/database.php` 中的 `DB_HOST` |
| **手机访问时投诉页无法打开摄像头** | 浏览器仅允许 `localhost` 或 HTTPS 域名调用 `getUserMedia` | 本地调试请使用 `http://localhost/...`，线上请启用 HTTPS，或直接使用**相册选择**上传 |

<br />

---

<a id="team"></a>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/team/team-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/img/team/team-zh-light.svg" />
    <img src="assets/img/team/team-zh-light.svg" alt="团队成员 - Miftahul Jannah (124240076), Sultannang Nandito Setiyawan (124240083), Wilda Ghoniyu Jiddan (124240085), Fatihah Nafis Az Zahra (124240106), Ardi Gunawan Pratama (124240115)" width="800" />
  </picture>
</div>

<br />

---

<div align="center">
  <sub>客户关系管理 (CRM) &middot; 信息系统专业 &middot; UPN Veteran Yogyakarta</sub>
</div>
