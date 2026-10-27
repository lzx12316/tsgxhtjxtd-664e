# 图书个性化推荐系统的设计与实现

> 🎓 **计算机毕业设计 · 图书个性化推荐系统的设计与实现**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/30.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>图书个性化推荐系统的设计与实现</h1>
<h2>项目概述</h2>
<p>本项目面向校园图书服务场景，设计与实现图书个性化推荐系统，提供图书信息展示、分类浏览、好书推荐、图书预约、退换图书、留言反馈、评论与收藏等前台服务，并提供后台对图书、分类、学生、预约、退换、评论、留言、收藏、管理员与轮播图的统一管理。系统采用 Vue 前端与 Spring Boot 后端一体化架构，基于 MySQL 存储数据，使用 MyBatis-Plus 完成持久层访问，使用 Shiro 实现登录认证与权限控制。适用人群为学生、读者及后台管理人员，用于提升图书信息管理与个性化阅读推荐效率。</p>
<h2>技术架构</h2>
<h3>前后端架构</h3>
<p>系统采用前端 Vue 页面与后端 Spring Boot 应用集成的整体架构。前台用户端与后台管理端均通过浏览器访问系统页面，页面请求由前端发起，后端通过 Controller 层接收请求并调用业务处理与数据访问逻辑，数据最终持久化到 MySQL 数据库。Shiro 负责系统访问过程中的认证与授权控制，FileController 与 ConfigController 分别提供文件上传和系统配置、轮播图相关能力。</p>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h3>数据库设计要点</h3>
<p>系统数据围绕图书业务、用户服务与后台管理三大方向组织。根据后台路由与控制器命名，核心数据对象包括图书信息、图书分类、好书推荐、图书预约、退换图书、图书信息评论、留言反馈、我的收藏、系统配置、管理员、学生等。</p>
<p>数据关系以图书信息为核心，图书分类用于组织图书信息，好书推荐用于前台推荐展示，图书预约与退换图书围绕读者图书服务展开，图书信息评论与收藏记录体现用户对图书内容的反馈与关注，留言反馈用于用户与系统之间的信息沟通，系统配置与轮播图用于首页展示与运营维护，管理员与学生用于系统访问主体管理。</p>
<h3>核心技术选型理由</h3>
<table>
<thead>
<tr>
<th>技术</th>
<th>选型理由</th>
</tr>
</thead>
<tbody><tr>
<td>Spring Boot</td>
<td>提供 Web 应用快速构建能力，内置容器，便于统一处理请求、响应、配置与启动。</td>
</tr>
<tr>
<td>MyBatis-Plus</td>
<td>在 MyBatis 基础上增强持久层开发能力，适合图书、预约、收藏、评论等结构化数据的查询与维护。</td>
</tr>
<tr>
<td>Shiro</td>
<td>用于实现系统登录认证与权限控制，保障前台用户端与后台管理端的访问安全。</td>
</tr>
<tr>
<td>MySQL</td>
<td>作为关系型数据库，适合存储图书、分类、用户、预约、退换、评论、收藏等业务数据。</td>
</tr>
<tr>
<td>Vue</td>
<td>用于构建前台与后台页面，提供组件化、交互式的用户界面。</td>
</tr>
<tr>
<td>validation-api</td>
<td>用于接口参数校验，保证输入数据符合业务处理要求。</td>
</tr>
<tr>
<td>commons-lang3</td>
<td>提供通用工具方法，增强字符串、对象处理等基础能力。</td>
</tr>
<tr>
<td>protobuf-java</td>
<td>作为依赖组件存在，为系统提供序列化相关扩展能力。</td>
</tr>
</tbody></table>
<h2>功能模块</h2>
<h3>前台用户端</h3>
<table>
<thead>
<tr>
<th>模块</th>
<th>功能描述</th>
</tr>
</thead>
<tbody><tr>
<td>前台首页</td>
<td>展示系统主入口，承载图书信息、好书推荐、留言反馈等主要浏览入口。</td>
</tr>
<tr>
<td>前台登录页</td>
<td>提供用户登录入口，用于进入个人中心、收藏、预约、退换等个人相关功能。</td>
</tr>
<tr>
<td>前台注册页</td>
<td>提供用户注册入口，用于创建前台用户账号。</td>
</tr>
<tr>
<td>图书信息列表</td>
<td>展示图书信息集合，便于用户浏览图书内容。</td>
</tr>
<tr>
<td>图书信息详情</td>
<td>展示单本图书的详细信息。</td>
</tr>
<tr>
<td>图书分类列表</td>
<td>展示图书分类信息，便于用户按分类浏览图书。</td>
</tr>
<tr>
<td>好书推荐列表</td>
<td>展示系统推荐图书集合，体现个性化推荐入口。</td>
</tr>
<tr>
<td>好书推荐详情</td>
<td>展示单条好书推荐信息。</td>
</tr>
<tr>
<td>图书预约列表</td>
<td>展示图书预约相关记录与入口。</td>
</tr>
<tr>
<td>图书预约详情</td>
<td>展示单条图书预约记录详情。</td>
</tr>
<tr>
<td>退换图书列表</td>
<td>展示图书退换相关记录与入口。</td>
</tr>
<tr>
<td>退换图书详情</td>
<td>展示单条退换图书记录详情。</td>
</tr>
<tr>
<td>图书信息评论列表</td>
<td>展示图书评论信息，便于用户查看他人反馈。</td>
</tr>
<tr>
<td>留言反馈列表</td>
<td>展示留言反馈内容，提供用户与系统之间的信息沟通入口。</td>
</tr>
<tr>
<td>个人中心</td>
<td>提供用户个人服务入口，便于查看与个人相关的信息。</td>
</tr>
<tr>
<td>我的收藏列表</td>
<td>展示用户收藏的图书信息。</td>
</tr>
</tbody></table>
<h3>后台管理端</h3>
<table>
<thead>
<tr>
<th>模块</th>
<th>功能描述</th>
</tr>
</thead>
<tbody><tr>
<td>后台登录页</td>
<td>提供管理员访问后台系统的入口。</td>
</tr>
<tr>
<td>后台首页</td>
<td>展示后台管理主界面，承载系统管理功能入口。</td>
</tr>
<tr>
<td>图书信息管理</td>
<td>对应 <code>/tushuxinxi</code>，用于维护图书信息数据。</td>
</tr>
<tr>
<td>图书分类管理</td>
<td>对应 <code>/tushufenlei</code>，用于维护图书分类信息。</td>
</tr>
<tr>
<td>好书推荐管理</td>
<td>对应 <code>/news</code>，用于维护前台展示的好书推荐内容。</td>
</tr>
<tr>
<td>图书信息评论管理</td>
<td>对应 <code>/discusstushuxinxi</code>，用于管理图书评论信息。</td>
</tr>
<tr>
<td>图书预约管理</td>
<td>对应 <code>/tushuyuyue</code>，用于管理图书预约记录。</td>
</tr>
<tr>
<td>退换图书管理</td>
<td>对应 <code>/tuihuantushu</code>，用于管理图书退换记录。</td>
</tr>
<tr>
<td>学生管理</td>
<td>对应 <code>/xuesheng</code>，用于维护学生相关信息。</td>
</tr>
<tr>
<td>留言板管理</td>
<td>对应 <code>/messages</code>，用于管理留言反馈内容。</td>
</tr>
<tr>
<td>我的收藏管理</td>
<td>对应 <code>/storeup</code>，用于管理用户收藏记录。</td>
</tr>
<tr>
<td>管理员管理</td>
<td>对应 <code>/users</code>，用于维护管理员账号信息。</td>
</tr>
<tr>
<td>轮播图管理</td>
<td>对应 <code>/config</code>，用于维护系统配置与首页轮播图信息。</td>
</tr>
<tr>
<td>文件上传支撑</td>
<td>由 FileController 提供，为图书图片、附件等资源上传提供接口能力。</td>
</tr>
<tr>
<td>通用接口支撑</td>
<td>由 CommonController 提供，支撑系统通用处理能力。</td>
</tr>
</tbody></table>
<h2>用户角色与权限</h2>
<table>
<thead>
<tr>
<th>角色</th>
<th>权限范围</th>
<th>可访问模块</th>
</tr>
</thead>
<tbody><tr>
<td>前台用户</td>
<td>访问前台图书浏览、推荐、预约、退换、留言、评论、收藏等用户服务功能。</td>
<td>前台首页、前台登录页、前台注册页、图书信息列表、图书信息详情、图书分类列表、好书推荐列表、好书推荐详情、图书预约列表、图书预约详情、退换图书列表、退换图书详情、图书信息评论列表、留言反馈列表、个人中心、我的收藏列表。</td>
</tr>
<tr>
<td>后台管理员</td>
<td>访问后台管理系统，对图书业务数据、用户数据、评论数据、留言数据、收藏数据、预约数据、退换数据、管理员数据与轮播图配置进行管理。</td>
<td>后台登录页、后台首页、图书信息管理、图书分类管理、好书推荐管理、图书信息评论管理、图书预约管理、退换图书管理、学生管理、留言板管理、我的收藏管理、管理员管理、轮播图管理。</td>
</tr>
</tbody></table>
<h2>项目特色与创新点</h2>
<ol>
<li><p>图书服务链路完整<br>系统覆盖图书信息浏览、图书分类、好书推荐、图书预约、退换图书、留言反馈、图书评论、我的收藏等前台服务，同时提供后台统一管理入口，形成从图书信息维护到用户服务使用的完整链路。</p>
</li>
<li><p>个性化推荐入口明确<br>项目围绕“图书个性化推荐”设计好书推荐模块，前台提供好书推荐列表与详情，后台提供好书推荐管理，使推荐内容可维护、可展示、可运营。</p>
</li>
<li><p>前后台一体化架构<br>前端 Vue 页面与后端 Spring Boot 应用集成部署，前台用户端与后台管理端共用统一后端服务，便于接口复用、业务统一和数据一致性管理。</p>
</li>
<li><p>权限控制与系统安全<br>使用 Shiro 实现认证与授权能力，为前台用户登录、注册以及后台管理员访问提供安全基础，保障系统核心功能不被未授权访问。</p>
</li>
<li><p>数据维护与运营配置能力<br>后台不仅管理图书、分类、预约、退换、评论、收藏等业务数据，还提供轮播图管理，使首页展示内容和运营入口具备可配置性。</p>
</li>
<li><p>工程结构清晰<br>Controller 按图书信息、图书分类、好书推荐、留言反馈、图书预约、退换图书、收藏、用户、配置、文件上传等业务划分，模块边界明确，便于后期维护与功能扩展。</p>
</li>
</ol>
<h2>部署环境</h2>
<table>
<thead>
<tr>
<th>环境项</th>
<th>要求</th>
</tr>
</thead>
<tbody><tr>
<td>JDK</td>
<td>需安装与项目依赖兼容的 JDK，具体版本未提供。</td>
</tr>
<tr>
<td>MySQL</td>
<td>用于存储图书、分类、用户、预约、退换、评论、收藏、留言、配置等业务数据。</td>
</tr>
<tr>
<td>Node.js</td>
<td>用于前端 Vue 项目依赖安装与页面构建。</td>
</tr>
<tr>
<td>npm</td>
<td>用于安装前端依赖与执行前端构建。</td>
</tr>
<tr>
<td>Maven</td>
<td>用于管理 Spring Boot、MyBatis-Plus、Shiro、MySQL 驱动等 Java 依赖。</td>
</tr>
<tr>
<td>浏览器</td>
<td>支持现代浏览器访问前台用户端与后台管理端页面。</td>
</tr>
<tr>
<td>Web 容器</td>
<td>Spring Boot 内置 Tomcat，可运行 Web 应用服务。</td>
</tr>
</tbody></table>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h4>前台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="前台首页"></a></p>
<h4>前台登录页</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="前台登录页"></a></p>
<h4>前台注册页</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="前台注册页"></a></p>
<h4>前台-好书推荐列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="前台-好书推荐列表"></a></p>
<h4>前台-图书信息列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="前台-图书信息列表"></a></p>
<h4>前台-图书信息评论列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="前台-图书信息评论列表"></a></p>
<h4>前台个人中心</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="前台个人中心"></a></p>
<h4>前台-留言反馈列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="前台-留言反馈列表"></a></p>
<h4>前台-我的收藏列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="前台-我的收藏列表"></a></p>
<h4>前台-好书推荐-详情</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="前台-好书推荐-详情"></a></p>
<h4>前台-图书信息-详情</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="前台-图书信息-详情"></a></p>
<h4>前台-退换图书列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="前台-退换图书列表"></a></p>
<h4>前台-图书分类列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="前台-图书分类列表"></a></p>
<h4>前台-图书预约列表</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/15.jpg" alt="前台-图书预约列表"></a></p>
<h4>前台-退换图书-详情</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/16.jpg" alt="前台-退换图书-详情"></a></p>
<h4>前台-图书预约-详情</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/17.jpg" alt="前台-图书预约-详情"></a></p>
<h3>后台管理端</h3>
<h4>后台-系统配置</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/18.jpg" alt="后台-系统配置"></a></p>
<h4>后台-图书信息评论</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/19.jpg" alt="后台-图书信息评论"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/20.jpg" alt="后台首页"></a></p>
<h4>后台-登录</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/21.jpg" alt="后台-登录"></a></p>
<h4>后台-留言板</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/22.jpg" alt="后台-留言板"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/23.jpg" alt="后台-公告信息"></a></p>
<h4>后台-收藏</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/24.jpg" alt="后台-收藏"></a></p>
<h4>后台-退换图书</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/25.jpg" alt="后台-退换图书"></a></p>
<h4>后台-图书分类</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/26.jpg" alt="后台-图书分类"></a></p>
<h4>后台-图书信息</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/27.jpg" alt="后台-图书信息"></a></p>
<h4>后台-图书预约</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/28.jpg" alt="后台-图书预约"></a></p>
<h4>后台-学生</h4>
<p><a href="https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/29.jpg" alt="后台-学生"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 图书个性化推荐系统的设计与实现 |
| 运行截图 | 本文 29 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github](https://geekcode.top/archives/%E5%9B%BE%E4%B9%A6%E4%B8%AA%E6%80%A7%E5%8C%96%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
