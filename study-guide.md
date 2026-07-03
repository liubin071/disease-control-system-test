## 一、全部课程文件清单

| 序号 | 文件 | 内容 | 掌握程度 |
|------|------|------|---------|
| 1 | [lesson-01-测试是什么.md](lesson-01-测试是什么.md) | 测试概念、用例五要素 | 基本掌握 |
| 2 | [lesson-02-等价类与边界值.md](lesson-02-等价类与边界值.md) | 等价类划分、边界值-1/0/+1 | 边界值好，等价类需多练 |
| 3 | [lesson-03-缺陷报告.md](lesson-03-缺陷报告.md) | Bug生命周期、报告七要素、严重程度vs优先级 | 会写，严重程度分级需注意 |
| 4 | [lesson-04-postman接口测试.md](lesson-04-postman接口测试.md) | Apifox/Postman使用、接口测试流程 | 能发请求，需多练 |
| 5 | [lesson-05-http基础.md](lesson-05-http基础.md) | URL/POST/GET/Header/Body/状态码、F12 | 概念清晰 |
| 6 | [lesson-06-mysql基础.md](lesson-06-mysql基础.md) | SELECT/WHERE/COUNT/GROUP BY/DESCRIBE | 会了但需翻笔记 |
| 7 | [lesson-07-项目测试报告.md](lesson-07-项目测试报告.md) | 测试报告结构、怎么写出可用的报告 | 已完成一份 |
| 补1 | [lesson-linux速通.md](lesson-linux速通.md) | 10个命令（tail/grep/ps/cd/ls...） | 只背了，没练过 |
| 补2 | [简历-测试方向-改版.md](简历-测试方向-改版.md) | 测试岗简历（纯文本版） | 已更新docx |

> 📄 最终产出：[测试报告-疾病预防系统。md](测试报告-疾病预防系统。md) — **简历附件，面试核心武器**

---

## 二、核心知识点速查（面试前过一遍）

### 面试必答 5 题

**Q1: 测试用例包含哪些要素？**
> 用例编号、测试标题、前置条件、操作步骤、预期结果。标题格式：「哪个页面/模块：什么操作 → 什么现象」

**Q2: 等价类和边界值是什么？**
> 等价类：把海量输入分组，每类挑一个代表，减少用例数量。有范围→1有效+2无效，必填→+1空值。边界值：每个边界测三个点（-1/边界/+1），因为程序员容易在边界写错不等式。

**Q3: 缺陷生命周期？**
> 发现Bug → 提交(New) → 分配给开发(Open) → 开发修复(Fixed) → 测试验证 → 通过则关闭(Closed)，不通过则重新打开(Reopen)

**Q4: 严重程度和优先级有什么区别？**
> 严重程度看技术影响（测试定），优先级看业务急不急（产品定）。严重的不一定优先（难触发的崩溃），优先的不一定严重（首页Logo歪了老板要炸）。

**Q5: GET 和 POST 有什么区别？**
> GET 是拿数据（没有Body），POST 是提交数据（有Body）。登录用 POST 因为要提交账号密码。

### 常用命令速记

| 类别 | 命令 | 一句话 |
|------|------|--------|
| SQL | `SELECT * FROM 表 WHERE 条件` | 查数据 |
| SQL | `SELECT COUNT(*) FROM 表` | 数行数 |
| SQL | `SELECT 字段, COUNT(*) FROM 表 GROUP BY 字段` | 分组统计 |
| SQL | `DESCRIBE 表` | 看表结构 |
| Linux | `tail -f 日志文件` | 实时看日志 |
| Linux | `grep "关键字" 文件` | 搜报错 |
| Linux | `ps -ef \| grep java` | 看服务活着吗 |
| Apifox | POST → URL → Headers(Content-Type) → Body(JSON) → 发送 | 接口测试五步 |

---

## 三、发现的Bug清单（你的毕设）

| # | 标题 | 严重程度 |
|---|------|---------|
| 1 | 登录接口返回密码明文 | 严重 |
| 2 | 角色下拉框未选时无提示 | 一般 |
| 3 | 用户名/密码缺长度和格式校验 | 一般 |
| 4 | 密码为空返回500而非明确提示 | 一般 |
| 5 | 用户表全部弱密码123456 | 一般 |
| 6 | 外出申请缺多状态测试数据 | 建议 |

---

## 四、后端启动命令（备忘）

```cmd
cd /d "F:\技术\new yuan ma\disease_control_project\disease_control\springboot\target"
chcp 65001 >nul
set "JAVA_HOME=F:\dvelop\java jdk"
set "PATH=F:\dvelop\java jdk\bin;%PATH%"
java -jar springboot-0.0.1-SNAPSHOT.jar
```

> 或双击 `F:\技术\testing\start-backend.bat`

### 数据库连接

```
MySQL: root / 123456 / xm_disease_control (19张表)
Navicat: 主机localhost / 端口3306 / root / 123456
```

### 测试账号

| 角色 | 用户名 | 密码 |
|------|--------|------|
| 管理员 | admin | admin |
| 用户 | liubin | 123456 |

---

## 五、后续自学路线图

### 短期（投简历前）

```
□ 每天上网随便打开一个网站，挑一个功能，写 3-5 条用例（5分钟）
□ 隔天打开 Navicat，对着毕设数据库随便查一张表（5分钟）
□ 每周打开 Apifox，测你毕设的其他接口（/register、/user/selectAll）
□ 逛网站时随手 F12 → Network，找一条 POST 看看 Body
□ 面试前一天：背 10 个 Linux 命令 + 5 道面试必答题
```

### 中期（入职后 3-6 个月）

```
□ 学会用禅道/Jira（公司会用哪个就学哪个）
□ 把 Fiddler/Charles 抓包工具装了玩玩
□ 学 Python 基础语法（变量/循环/函数/字典）
□ 学 Python + requests 库做接口自动化
```

### 长期（入职后 6-12 个月）

```
□ Selenium 网页自动化（Python版）
□ Pytest 测试框架
□ JMeter 性能测试入门
□ Jenkins 持续集成概念
```

---

