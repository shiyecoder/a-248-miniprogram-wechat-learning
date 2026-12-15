# 基于SpringBoot+微信小程序的语言学习闯关小程序的设计与实现

**项目编号** `A-248`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-248，基于SpringBoot+微信小程序的语言学习闯关小程序的设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供用户、通知、Levels、统计、知识、Languages等后台管理能力，保证基础数据可维护、业务记录可追溯。

为普通用户提供用户、通知、Levels、统计、知识等前台功能，覆盖从进入到办结的完整链路。

**功能范围覆盖**　多语种关卡体系、七类交互题型、进度与连击记录、BOSS 战闯关、成就与每日任务、排行榜。

#### 核心功能

**系统特点**

- **角色划分**　admin / user，权限通过用户表的角色字段控制。
- **数据规模**　32 张业务表、149 个接口、20 个功能模块，表与表之间通过主外键与业务字段关联。
- **状态驱动**　1 个字段使用枚举值表达业务状态（如 users.grade），状态流转在服务层集中处理，前端只做展示。
- **技术要点**　Token 鉴权、文件上传、分页查询、小程序本地缓存登录态。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　当前进度 / 是否已解锁 / unlocked_at / 创建时间 / 更新时间 / 成就ID / 用户ID。

- **展示列**　密码 / last_login / 是否超级用户 / 用户名 / 名字 / 姓氏 / 邮箱 / 是否员工。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **索引**　主键与常用查询字段（如 achievements、auth_group、auth_group_permissions）建立索引，32 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

数据库中默认导入了 admin 用户，密码为 admin123（BCrypt 哈希存于 duolingo.sql，初次登录后必须立即修改）。

- **微信登录任意 code 都成功**　后端 WECHAT_APPID/SECRET 未配置，触发 mock 后门，详见《代码审查报告》§2.10。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![小学端学习首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/01.jpg)
[![成就中心](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/02.jpg)

[![学习报告](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/03.jpg)
[![小学端个人中心](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/04.jpg)

[![大学端学习首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/05.jpg)
[![大学端题库](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/06.jpg)

[![学习路径](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/07.jpg)
[![课程学习](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/08.jpg)

[![学习账号登录](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/09.jpg)
[![小学端关卡地图](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-248/10.jpg)

图片来自项目原始截图、本地运行截图（演示数据）。

### 功能要点

- 多语种关卡体系、七类交互题型、进度与连击记录、BOSS 战闯关、成就与每日任务、排行榜

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
