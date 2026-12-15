# 基于JavaWeb的社区高血压慢性病健康管理系统设计与实现

**项目编号** `A-039`  
**技术栈** Java

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-039，基于JavaWeb的社区高血压慢性病健康管理系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一套面向社区卫生服务中心的高血压慢性病健康管理平台，基于 SSM（Spring + SpringMVC + MyBatis） 框架开发，使用 MySQL 数据库、IDEA 开发工具。系统面向三类用户：社区管理员、医护人员、高血压患者，旨在实现社区高血压健康管理的信息化、规范化，简化管理流程，降低管理成本。

#### 适用角色

- **社区管理员**　系统的最高权限用户，负责系统整体管理、用户管理、数据维护等。
- **医护人员**　社区卫生服务中心的医生/护士，负责患者健康管理、随访、健康指导等。
- **高血压患者**　被管理的慢性病患者，可查看自身健康数据、接收健康指导等。

#### 核心功能

**用户注册**

- 支持三种角色（管理员、医护人员、患者）的账号注册。
- **医护人员注册需包含**　所属科室、职称等专业信息。
- **患者注册需包含**　性别、年龄、身份证号、联系地址等基本信息。

根据用户角色自动跳转到对应的功能首页。

**用户管理（管理员）**

管理员可查看所有用户列表（支持按角色筛选）。管理员可对用户进行增删改查操作。管理员可启用/禁用用户账号。

**患者信息管理**

- 支持患者基本信息的增删改查（CRUD）。
- **基本信息**　姓名、性别、年龄、身份证号、联系电话、家庭住址。
- **病史信息**　高血压确诊时间、高血压分级、既往病史、家族病史。

**血压数据记录与查询**

支持按时间范围查询患者的血压历史记录。患者本人可查看自己的血压数据记录。

**随访记录管理**

医护人员可创建患者的随访记录。支持查看患者的历史随访记录列表。支持随访记录的修改和删除。

**随访提醒**

系统根据随访计划自动生成随访提醒。支持按日期筛选即将到期的随访任务。

**健康知识发布**

- 管理员/医护人员可发布高血压相关的健康知识文章。
- **文章内容包含**　标题、分类、正文内容、发布时间、发布者。

- **支持按分类筛选文章（如**　饮食指导、运动建议、用药常识、疾病科普等）。

**患者统计**

按高血压分级统计患者分布。按性别、年龄段统计患者分布。

支持查看患者血压变化趋势（可简单的列表或图表展示）。

**随访统计**

统计已完成/未完成的随访数量。统计各医护人员的随访工作量。

**核心数据实体**

- **用户（User）**　用户ID、用户名、密码、真实姓名、角色类型、联系电话、状态。
- **患者信息（Patient）**　患者ID、关联用户ID、性别、年龄、身份证号、地址、确诊时间、高血压分级、既往病史、家族病史、用药情况。
- **血压记录（BloodPressure）**　记录ID、患者ID、收缩压、舒张压、心率、测量时间、备注、录入人。
- **随访记录（FollowUp）**　随访ID、患者ID、医护人员ID、随访日期、随访方式、随访内容、血压值、用药建议、生活指导、下次随访日期。
- **健康知识（HealthArticle）**　文章ID、标题、分类、内容、发布者ID、发布时间。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![演示视频 00:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-039/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-039」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
