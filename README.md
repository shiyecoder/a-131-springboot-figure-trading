# 基于SpringBoot+Vue的手办交易全流程与社群互动一体化平台

**项目编号** `A-131`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-131，基于SpringBoot+Vue的手办交易全流程与社群互动一体化平台」。具体材料以回复为准。

## 项目简介

为管理员提供商品、订单、用户、帖子、退款、支付等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　手办发布与议价、担保交易放款、瑕疵与拆封标注、IP 圈子、晒图测评帖、关注评论私信。

后端由 ProductConsultController、ProductController 承载，对应前端页面 1 个。

#### 适用角色

- **超级管理员（admin）**　拥有全部权限，包含菜单管理。
- **管理员（运营）**　拥有运营管控菜单（不含菜单管理）。
- **普通用户（买家/卖家合一）**　交易、社群、消息、个人中心。

#### 核心功能

**用户管理**

- 添加 / 修改 / 删除 / 查询用户（分页、按昵称/手机号/状态搜索）。
- **账号违规审核**　警告 / 限流 / 封禁 / 解封。

**商品管理**

添加 / 修改 / 删除商品（图片上传组件，多图）。商品检索（IP、品类、品相、价格区间、卖家、状态）。商品真伪 / 品相审核（鉴定报告查看 + 通过/驳回 + 备注）。

**交易管理**

查看全平台交易记录（订单状态、金额、买卖双方）。处理退款 / 维权申请（同意/驳回，附管理员备注）。协助处理订单异常（如长期未收货 → 系统介入确认）。

**社群管理**

- **论坛板块**　新增 / 删除 / 修改（板块名称、描述、图标、排序）。
- 帖子审核 / 互动记录查看（点赞、评论数）。
- 违规内容审核 / 下架（封禁帖子或用户）。

**系统管理**

- **菜单管理（仅超管可见）**　菜单 CRUD、菜单类型（目录/菜单/按钮）、图标、路由、组件、排序、隐藏。
- **角色分配菜单**　树形勾选并保存（菜单管理项隐藏）。
- **个人中心**　修改个人信息 / 修改密码 / 上传头像（上传后右上角实时同步显示）。

**后台首页（数据统计大屏，5–7 图表，一屏显示）**

- **总览卡片**　用户数、商品数、订单数、订单总金额、待审核数、待处理工单。
- **横向柱状图**　销售额 TOP 卖家。

**管理手办信息（卖家）**

申请手办鉴定（上传手办多角度图 + 描述 → 待管理员审核）。添加 / 修改 / 删除商品信息（图片上传）。

**交易管理（卖家/买家）**

- **处理退款 / 维权申请（卖家**　同意 / 驳回，附理由）。
- 查看订单、执行发货操作（填写物流单号）。

发布 / 删除自己的帖子（富文本 + 多图上传）。

**消息管理**

- **查看各类通知**　订单 / 审核 / 咨询消息分类。
- 回复买家咨询（即时消息列表）。

**查看交易订单（买家）**

- **查看订单状态**　付款 → 发货 → 收货 → 完成。
- 发起退款 / 维权（未确认收货前）。

按品类 / 品相 / 价格 / 关键词检索（搜索条件中下拉框宽度足够但不过宽）。

**个人信息管理**

- 维护个人基础信息（昵称、手机号、邮箱、性别、生日、个性签名）。
- **收货地址**　创建 / 修改 / 删除 / 设为默认（多份）。
- 头像上传（上传完成后右上角即时刷新）。

**最终阶段任务**

排查列表字段一致性、前后端接口契合、业务闭环。浏览器自动化测试（先验证数据库导入，每步截图，依据截图修复）。重做登录注册页（生成主题背景图）。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，17 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/02.jpg)

[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/03.jpg)
[![演示视频 00:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/04.jpg)

[![演示视频 01:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/05.jpg)
[![演示视频 01:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/06.jpg)

[![演示视频 01:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-131/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-131」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
