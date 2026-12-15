# 基于SpringBoot+微信小程序的舞龙舞狮服务平台

**项目编号** `A-245`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-245，基于SpringBoot+微信小程序的舞龙舞狮服务平台」。具体材料以回复为准。

## 项目简介

本项目旨在构建一个集文化展示、资源整合、互动体验于一体的舞龙舞狮文化传播服务平台。系统分为三端：管理后台（Vue3+ElementPlus）、后端服务（SpringBoot+MyBatis+MySQL）、微信小程序端（原生语法）。

为管理员提供用户、比赛、课程、仪表盘、轮播图、文章等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统管理，拥有全部权限，可管理所有模块数据。
- **普通用户(user)**　小程序端用户，可浏览文化资讯、报名课程/赛事、分享作品、参与问答。
- **角色列表（分页、搜索**　角色名称/状态）。
- 新增/编辑角色（角色名称、角色标识、排序、状态、备注）。
- 分配菜单权限（树形菜单选择，隐藏"菜单管理"选项）。
- 新增/编辑菜单（菜单名称、父菜单、路径、图标、排序、类型、状态）。

#### 核心功能

**用户管理**

- **用户列表（分页、搜索**　用户名/手机号/状态）。
- 新增/编辑用户（用户名、密码、昵称、手机号、邮箱、头像、状态、角色）。

**文化科普管理**

- **文章列表（分页、搜索**　标题/分类/状态）。
- 新增/编辑文章（标题、分类[龙狮起源/流派分类/表演形式/文化历史]、封面图片上传、内容富文本、作者、状态、发布时间）。
- **文章分类**　龙狮起源、流派分类、表演形式、文化历史。

**传承人管理**

- **传承人列表（分页、搜索**　姓名/流派/地域）。
- 新增/编辑传承人（姓名、头像上传、流派、地域、简介、荣誉成就、联系方式、状态）。

**狮团管理**

- **狮团列表（分页、搜索**　团名/地域/状态）。
- 新增/编辑狮团（团名、logo图片上传、地域、成立时间、团长、联系电话、团队简介、团队规模、表演类型[舞龙/舞狮/龙狮兼备]、状态）。

**赛事活动管理**

- **赛事列表（分页、搜索**　赛事名称/状态/类型）。
- 新增/编辑赛事（名称、封面图片上传、类型[比赛/表演/交流活动]、地点、开始时间、结束时间、报名截止时间、参赛人数上限、赛事简介、状态[未开始/报名中/进行中/已结束]）。

- **报名列表（分页、搜索**　赛事名称/报名人/状态）。

**课程培训管理**

- **课程列表（分页、搜索**　课程名称/类型/状态）。
- 新增/编辑课程（名称、封面图片上传、类型[舞龙基础/舞狮基础/高级技巧/鼓乐配套]、讲师、课时、费用、人数上限、上课地点、开课时间、课程简介、状态）。

新增/编辑问答（标题、分类[文化常识/技艺知识/历史典故/赛事规则]、问题内容、答案、状态）。

**作品分享管理**

- **作品列表（分页、搜索**　标题/作者/状态）。
- **作品信息**　标题、图片上传、描述、作者、点赞数、状态[待审核/已通过/已驳回]。

**公告通知管理**

- **公告列表（分页、搜索**　标题/类型/状态）。
- 新增/编辑公告（标题、类型[系统公告/活动通知/赛事通知/文化动态]、内容、状态、发布时间）。

**个人中心**

查看/修改个人信息（昵称、手机号、邮箱）。上传头像（上传后同步右上角显示）。

**管理后台首页统计（5-7个图表，一屏展示）**

用户注册趋势折线图（近7天）。系统数据概览卡片（用户总数、文章总数、狮团总数、赛事总数、课程总数）。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

所有时间格式化使用全局函数统一处理。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:19](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/01.jpg)
[![演示视频 00:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/02.jpg)

[![演示视频 00:28](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/03.jpg)
[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/04.jpg)

[![演示视频 01:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/05.jpg)
[![演示视频 01:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/06.jpg)

[![小程序注册页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/07.jpg)
[![演示视频 00:19](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/08.jpg)

[![演示视频 00:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/09.jpg)
[![演示视频 00:28](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-245/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-245」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
