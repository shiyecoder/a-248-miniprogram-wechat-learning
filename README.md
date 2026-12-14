# 基于SpringBoot+微信小程序的语言学习闯关小程序的设计与实现

**项目编号** `A-248`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-248，基于SpringBoot+微信小程序的语言学习闯关小程序的设计与实现」。具体材料以回复为准。

### 项目简介
本系统以 **Spring Boot 2.7.18 + Vue 3.x + uni-app + MySQL 8.0.33** 为技术栈，目标是构建一套“角色清晰、流程完整、数据可查”的语言学习闯关小程序，具体目标包括：
- 为管理员提供用户、通知、Levels、统计、知识、Languages等后台管理能力，保证基础数据可维护、业务记录可追溯；
- 为普通用户提供用户、通知、Levels、统计、知识等前台功能，覆盖从进入到办结的完整链路；
- 以 32 张数据表承载业务实体，保证achievements、auth_group、auth_group_permissions、auth_permission之间的关联关系在数据库层面有明确约束；
- 对外提供 149 个接口，前后端通过统一的响应结构（code / message / data）交互，降低联调成本；
- 功能范围覆盖：多语种关卡体系、七类交互题型、进度与连击记录、BOSS 战闯关、成就与每日任务、排行榜；
- 在部署上只依赖 JDK 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

### 功能要点

- 多语种关卡体系、七类交互题型、进度与连击记录、BOSS 战闯关、成就与每日任务、排行榜

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
