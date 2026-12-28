---
title: "PHP 8 下维护老系统（续）：chanzhiEPS、SourceBans++ 与 ranzhi 前端换引擎"
author: "学姐大人"
date: 2026-10-03
categories:
  - "开发工具"
tags:
  - "php"
  - "php8"
  - "legacy"
  - "migration"
  - "sourcebans"
---

> 本文是《[PHP 8 下维护老系统](/2026/10/03/php8-legacy-system-migration/)》的续篇，记录 chanzhiEPS、SourceBans++ 两个老系统的移植修复，以及 ranzhi 换前端引擎的一次完整失败记录。

## 十七、附二：chanzhiEPS 的 PHP 8.4+ 移植

同一时期还把一个老建站/电商系统从 PHP 5 时代搬到 PHP 8.4+。体量和写法都和 Discuz 不同，但踩的坑高度重合。

**先抛开旧文档，从代码事实重写项目说明。** 旧文档里有 8 处事实是错的：模块数是 44 不是 45、前后台权限配置在 `system/config/front.php` 与 `admin.php` 并按 `RUN_MODE` 加载、前台视图在 `www/template/`、主题样式在 `www/theme/<template>/<theme>/style.less` 由 `ui` 模块调 lessc 编译、扩展只有模块内 `ext/`、仓库既没有 Composer autoload 也没有自动化测试。**改老系统之前先花半天确认文档说的对不对，比直接动手省时间。**

**又是 `char(32)` 装不下 bcrypt。** 安装时管理员创建失败，根因还是密码列按 md5 长度设计、而代码已改用 bcrypt（60 字符）。改 `varchar(255)` 并补一条 `upgrade5.2.1.sql`——这个月已经是第二次踩同一个坑（第一次在 Discuz 2.5）。

**`error` 控制器与 PHP 内置 `Error` 类冲突。** 类名直接不可用，只能重命名成 `errorControl`，同时让路由支持 `<module>Control` 的类名约定。

**PHP 8.4/8.5 的弃用项一串。** 编译期扫描出 **39 处**：`E_STRICT` 常量、`trigger_error(E_USER_ERROR)`、`exit(header(...))`、反引号运算符、分号形式的 `case`、隐式 nullable、可选参数位于必选参数之前、动态属性、`preg_match` 传 null 参数。另外移动端模板里**未加括号的嵌套三元表达式在 PHP 8 起是致命错误**——这个只有 `php -l` 扫得到，跑起来才报就晚了。

**升级流程里 lessc 报错。** 主题编译时把颜色类型标记当数字相乘，PHP 8 直接 TypeError；另有浮点取模的隐式转换。两处修完，`5.2_php8 → 5.2.1 → 5.2.2` 的升级链路才跑通。

**CLI 工具全挂。** `xrcli` 还引用着 `E_STRICT`、且缺 `DS` 常量；`check.php` 的 config 存根触发动态属性弃用。两个都要把退出码修回 0，否则自动化链路会一直以为失败。

**主题调试的几轮反复值得记**：首页那圈紫色其实是轮播 `.carousel-caption` 的背景、不是主题色溢出；头部左右被裁切是没按 1170px 容器居中；改完 CSS 浏览器还显示旧样式，需要重新编译主题并更新 `customVersion` 强制刷新。

**验证结果**：PHP 8.5.12 下 **1208 个 PHP 文件 `php -l` 全过**（0 语法错误、0 编译期弃用），含演示数据全新安装成功、管理员密码以 bcrypt 完整存储，前后台主要页面 200 且无 Deprecated/Warning。顺手删掉了内置的在线主题市场（入口、页面、API、菜单、权限、语言一并清），按主站视觉规范新建了一套紫色模板与主题。

**一个环境前提**：本机没有 `php` 命令，所有 `php -l` / `check.php` / `xrcli` 的验证都得在 podman 容器里跑——所以第一阶段的文档只能靠读脚本内部的依赖逻辑来确认用法，不能凭"文档这么写"。

## 附四：SourceBans++ 的两个空值与 ID 语义坑

线上一个 SourceBans++ 后台页面报 `Warning: Undefined array key 0`，用 Podman 在本地复现：MySQL 5.7 + PHP 8.5-fpm + nginx 三个容器（host 网络），数据库直接导入生产快照，rootless podman 绑不了 80 就用 8082。

**第一处：查询无结果时直接下标取值。** `GetRow` 没有匹配行返回 `null`，代码却直接 `$web_group[0]`；编辑「服务器管理组」时 `sb_groups` 里没有同 id 记录，于是触发告警。改成 `isset($web_group[0]) ? intval($web_group[0]) : 0`。

**第二处：同一个 `id` 被当成三套组表的键。** 页面用 `type` 区分「网页管理组 / 服务器管理组 / 服务器组」，但代码仍拿 `$_GET['id']` 去查用户表：`type=srv&id=1` 命中了用户 `ruojiner`，标题显示错人；`type=web&id=2` 查无用户返回 `null`，`str_replace` 收到 `null` 又产生 3 条 Deprecated。修法是按 `type` 从 `sb_srvgroups` / `sb_groups` 取 `name`，并用 `?? ''` 兜底。

**本地复现的两个前提**，缺一个就会误判：

- `display_errors=Off` 时 HTTP 200 不代表没有诊断——`E_ALL` 告警只进容器 stderr，必须查 `podman logs`；
- 容器用 UTC、宿主是 GMT+8 时，`podman logs --since` 的时间边界不可靠。定位到最后一条诊断的行号后 `tail -n +N` 更稳。

**还要先做基线对照。** `type=web&id=2` 的 3 条 Deprecated 在第一次修复前后都存在，如果不先复测隔离，很容易算到本次改动头上。

顺带补了一份权限模型文档：网页管理组是整数位掩码、服务器管理组是 SourceMod 字母串 + immunity、服务器组只用于打包服务器（`flags` 恒 0）；`srv_flags` 是 `admins.srv_flags . sb_srvgroups.flags` 拼接，不是覆盖。**老系统的「同名不同表」比函数 bug 更常见，先把 ID 属于哪张表写清楚，再改代码。**

## 附五：ranzhi 换前端引擎：两次尝试与一次彻底回滚

ranzhi 是禅道同厂的 PHP OA，前端还停在 ZUI 1 + jQuery 1.9。这次想把它整体换到 ZUI 3，结果两轮都被用户判定「无法使用」，最后完整回滚。这一段记的不是成功学，是过程和判断。

**第一轮：兼容层方案。** 全站 478 个视图里 `form-control` 1092 处、`panel` 776、`pager` 758、`table-*` 704、`data-toggle` 303，这不是「换个 CSS」，是把 UI 引擎整个换掉。做法是构建 ZUI 3.1.0 产物，写一个 16KB 的 `zui3-init.js` 接管 Modal/dropdown/tooltip/popover/tabs 并补 `$.zui`、`bootbox`、`sortable` shim，再从旧 `all.js` 提取 7 个 jQuery 扩展。945 个 PHP 文件 lint 0 错误、173 条无参路由 0 Fatal，登录/列表/表单/考勤/CRM 都能渲染。

问题出在「能跑」和「能用」之间：删掉 `all.js` 后 `my.js` 首行就抛错（`$.setAjaxForm` 等扩展随它消失），后台功能大面积缺失；`zui.js` 内置 Cash 无条件执行 `window.$=g`，把 jQuery 顶掉；tooltip 把业务 `data-id='2'` 当选择器拼成 `#2` 直接报错。用户判定「仍然无法使用」，回滚。

**第二轮：完整重写。** 评估给出 14~18 个工作日、7 阶段的方案，然后阶段 0-6 全部落地：332 个文件、110+ 表单转换、15+ 个 ZUI1 shim、945 文件 lint 0、175 中英路由×2 + 54 带参路由×2 全 0 Fatal、15 个表单页冒烟 14/15、POST 创建待办/文档闭环成功、死链 0。技术指标全绿。

用户再次判定「仍然无法使用」。这次彻底回滚：HEAD 回 `ef1399d`、删分支、`DROP DATABASE` 后重导 `db/ranzhi.sql`（70 张表），回滚后 175 路由 0 Fatal、桌面 47 图标 8 块正常。

**这里最值得记的不是坑，是判断：**

- **「全绿」和「用户验收」是两个不同的验收标准**：lint、路由、冒烟全过，用户点两下就是「用不了」，视觉连续性、操作习惯和肌肉记忆，这些指标测不出来；
- **UI 引擎大版本替换不要用兼容层过渡**：shim 补得越多，行为差异越隐蔽，出了问题也越难归因（到底是 shim 不对、还是页面该改）；
- **回滚要做完整**：代码回滚不等于回滚完。数据库结构、测试数据和分支都要一起回，否则「看起来回滚了」下次还会踩同一坑。

具体的坑也留几条：源码包无 `.git` 会让构建脚本的 `git rev-parse HEAD` 失败，临时 `git init` 可解；`css::import` 只拼 `?v=4.2.1`，CSS 改动永远命中旧缓存，要改导入函数识别已有 query；`.row` 负 margin + `.page-content` padding 会造成全站横向溢出 30px；表单转换器只认精确 `table-form` 类名，带 `w-p60` 的 57~60 个文件全被漏掉——批量转换要按「匹配到就转、匹配不上要报数」做，不能静默跳过。

## 附六：ranzhi v4.2.2——119 条审查报告的核实与安全加固

一份 119 条问题的代码审查报告摆在面前，第一件事是核实哪些是真的。

**先证伪。** R1 说 `commonModel::tidyMOney()` 拼写错、订单页必然 500，实测是误报：`app/sys/common/model.php:1375` 是 `tidyMoney`，PHP 方法名不区分大小写，`tidyMOney()` 能正常调用。R2「订单被插入两次」也要按实际执行路径复核。报告里的「严重」项先抽验代码，能省掉一批白干。

**A+B 档完整修复**：`cash/trade/control.php` 的 `$i + 1;` 改 `$i++;`（fee 不再覆盖主记录）；crm 三处导出的 `nextDate` 不再错拷 `contactedDate`；invoice 税额改服务端按 `amount × taxRate / 100` 重算、用户提交的 `taxAmount` 忽略；注入修复；随后把认证、CSRF、SSO、XSS、权限、安装器这些剩余项全部处理。

**v4.2.2 发布**：数据库变更只写进安装脚本 `db/ranzhi.sql`（InnoDB、索引、password 字段，含存量库 ALTER SQL），没有部署 SQL 就不该凭空写升级脚本。三个提交拆分：`6833754` 全 Web 安装 + InnoDB schema、`b33c096` 安全加固与运行修复、`4362883` 版本与文档；tag `v4.2.2`。

两个具体的坑：

- **安装器的表名前缀替换会误伤索引名**：给 `cash_trade` 加的索引名 `type_date` 带下划线，被安装器「表名前缀替换」正则当成表名替换，建表在第 28 张失败。正则只该匹配 `CREATE/DROP TABLE` 后面的表名，不能扫所有标识符；
- **PHP 语法验证走 podman php8.5 镜像**，本机没有 PHP CLI；CSRF/password_hash/系统性 XSS 属于 C 档，要么整体做要么明确不做，别做一半。

## 附七：discuz-410 的安装向导与版本号

一个 PHP 8.5 的 Discuz 4.1.x 维护分支，4.1.3 发布时遇到两个问题。

**安装向导在发布包里丢了。** 本地开发时它还在，打出来的包里没有——Lint 测不出来，只有下载发布包核对文件才发现。补回后在同目录 `AGENTS.md` 加一条硬规则：**禁止自动删除 `install.php`**。发布后要核对包内关键文件，这类缺失是静默的。

**界面版本号有两个来源。** 页脚读的是 `cache_settings.php` 里的缓存值，可能长期不更新；而代码里的版本常量在 `discuz_version.php`。修法是让 `include/common.inc.php` 始终从 `discuz_version.php` 同步 `$version`，实测把测试站缓存里的版本改成 4.1.0，页脚仍显示 4.1.3。

顺带修了一处反复触发的告警：`viewthread.php:12` 重复 `define('CURSCRIPT','viewthread')`，每次访问一条，经 `/redirect.php` 进入时更明显。老论坛的 `define` 告警常被 redirect 链路放大，要看 12 行上下文找重复包含，而不是压掉错误输出。

**重发同版本的正确姿势**：删旧 Release 与 tag，基于新提交（`01beb33`）重建同名 tag 并触发 Actions——tag 不能移动，但「失败且没出资产」的版本可以删了重建。

## 附八：xiuno-bbs 4.1.1 全仓安全审查与多主题

同一套 PHP 老论坛（Xiuno BBS 4.1.1，23 个启用插件）做了一轮 6 子代理并行审查（68 条，Critical 4）+ 7 阶段 Fixer，修完发 4.1.1 并加了多主题插件。

**能直接 Web 访问的运维脚本是最快的一条路。** `tool/resetpw.php` 没有鉴权，硬编码 salt 就把 uid=1 密码重置为 `1`；`tool/save_remote_image.php` 可公网直访，`file_get_contents` 任意外链 + `while(1)`。两者都删/改 CLI 门禁，Nginx 直接封 `/tool/`、`/conf/`、`/tmp/`、`/log/`、`/xiunophp/` 和 `/upload/*.php`。

**`db.func.php` 先 `addslashes` 再 `is_int` 恒假。** 于是数值列被加引号，`views=views+1` 的写法也乱。修法是先判数值类型再转义，列名和子操作符都白名单。

**富文本净化不要用正则黑名单。** `sitebrief` 原来用 `preg_replace` 黑名单，实体编码（`&#106;avascript:`）和控制字符就能绕过；换成 `DOMDocument` 白名单（只允许 `br/b/strong/i/em/u/p/a/span`，剥离全部属性、`<a>` 只留校验过的 href），没有 DOMDocument 时用正则白名单降级。

**CSRF 同源校验要对齐端口。** `parse_url(..., PHP_URL_HOST)` 不带端口，而 `HTTP_HOST` 含非默认端口，导致合法 POST 被误拒；再加 `$csrf_ok = TRUE` 让 Origin/Referer 全缺失时放行。统一成一个 `admin_check_same_origin()`：规范化 host、忽略默认端口 80/443、都缺就拒绝。

**覆盖升级后 `tmp/model.min.php` 是旧编译产物。** `DEBUG=0` 加载 `.min.php`，只改源码不重新 merge 不生效，首页会在新调用处直接 fatal 截断。加 `XIUNO_CODE_VER` + `build_<ver>.flag`，首次访问自动清 `tmp/*.php`、`tmp/*.htm` 并重建。

**`information_schema.table_rows` 对 InnoDB 是估算值。** 核对 `eps_statregion` 显示 0 行，实际 4209 行——要解析 SQL 的 `COUNT` 才能确认没丢数据。另外插件 hook 文件名拼错（`user_creaet_get_post.php`）不会报错、只是永远不生效，改名后必须清 `tmp/` 并检查编译产物。

主题侧：`theme` cookie 过滤规则只允许 `\w+`，含 `-` 的主题 key 会被过滤删掉——主题 key 用无连字符单词，明暗维度放 `data-theme`；桌面布局规则忘记包 `@media` 会覆盖移动端；Bootstrap 的 clearfix 伪元素切到 Grid/Flex 会占走一个格子。


## 总结

这两个案例和 Discuz、Delphi 的坑高度重合，但有两件事更突出：

- **改老系统之前先核对文档**——chanzhiEPS 的旧文档有 8 处事实错误，按文档直接动手会白干半天；
- **同一个 ID 可能属于三套表**——SourceBans++ 的组管理与用户查询共用 `$_GET['id']`，`type` 不同、表不同，空值兜底和按类型取字段必须一起改。

编码与错误可见性的经验可以回看主篇：[PHP 8 下维护老系统：静默失效、致命错误与编码约束](/2026/10/03/php8-legacy-system-migration/)。
