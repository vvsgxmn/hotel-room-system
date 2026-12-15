# 基于SpringBoot+Vue的酒店客房管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向酒店客房日常运营与住客在线预订服务场景的酒店客房管理平台，针对传统酒店房态更新滞后、住客预订与退房登记流程繁琐、客房附加服务响应不及时以及住客评价反馈难以闭环跟踪等痛点，将酒店宣传与房型展示、在线客房预订、入住订单与退房办理、客房服务申请以及入住评价审核整合于统一前后端分离工程中，构建“房型展示—在线预订—入住服务—退房评价”的酒店运营闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 Spring Security 与 JWT 实现住客前台与管理员后台的角色权限隔离；内置房型图文轮播、空房状态与预约校验、订单与退房核销流转、邮件通知以及 ECharts 经营数据看板等核心能力，适合作为毕业设计、课程设计与酒旅信息化实践参考。

## 主要功能模块

- **住客认证与权限隔离管理**：基于 Spring Security + JWT 实现住客注册登录与后台管理员鉴权，支持个人信息维护、密码修改及邮件验证通知
- **酒店信息与首页轮播展示**：支持管理员维护酒店基础介绍资料与首页 Banner 轮播图片，前台首页动态呈现酒店形象与主推房型活动资讯
- **房型图库与客房在线展示**：支持房型分类配置、多图画廊上传及具体房间状态维护，住客可在客房展示与详情页直观浏览房型设施与实时价格
- **在线预订与预约审核流转**：住客选定房型与入离日期即可在线提交预订申请，在我的预约页跟踪确认状态，管理员在后台统一审核并调配房间
- **订单结算与退房办理闭环**：实现预订转化订单后的支付状态管控与退房登记管理，管理员可在后台完成订单核销、退款处理与退房结算归档
- **客房附加服务工单管理**：支持住客在入住期间通过系统提交客房保洁、物品配送等延伸服务请求，后台服务模块集中接收并跟踪服务处理进度
- **入住评价发布与内容审核**：住客在完成入住订单后可对房型体验与服务质量进行评分评价，管理员可在后台对评价内容进行查看与合规审核
- **酒店运营数据可视化看板**：基于 ECharts 在管理后台仪表盘集中统计酒店房型入住率、预约订单趋势与营收概览，辅助管理者优化房态运营

## 技术架构

- **后端**：Spring Boot 2.7.18 + Spring Security + MyBatis-Plus + MyBatis + JWT + Lombok
- **前端**：Vue 3 + Vue Router + Pinia + Element Plus + ECharts + Axios
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/03-%E5%AE%A2%E6%88%BF%E5%B1%95%E7%A4%BA.png" alt="03-客房展示" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/04-%E6%88%BF%E9%97%B4%E8%AF%A6%E6%83%85.png" alt="04-房间详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/05-%E6%88%91%E7%9A%84%E9%A2%84%E7%BA%A6.png" alt="05-我的预约" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/06-%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5.png" alt="06-后台首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/07-%E6%88%BF%E9%97%B4%E7%AE%A1%E7%90%86.png" alt="07-房间管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/08-%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png" alt="08-订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hotel-room-system/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
