# 文档目的
很多国内的开源系统没有系统性的介绍，让人无法了解系统好坏、优劣。
本文尝试对系统进行整体层面上的分析，已便于更快了解系统，能进行二次开发。

# 预期读者
本文预期读者为系统二次开发人员、系统分析师、软件架构师、技术经理等偏技术的IT人员。

# 系统简介
本文分析对象为开源客户管理及进销存财务系统（ECP）。[系统源码地址](https://github.com/loyin/ecp)
版本为master(最后一次提交时间为2014/12/14)

# 补充说明
安装请参考：http://blog.csdn.net/freewebsys/article/details/49659485
这篇文章已对系统进行了初步分析，但鉴于分析的深度还无法进行二次开发。所以本文将继续分析。

# 系统分析

## 实体关系（ER）分析
系统业务模块有：CRM(客户关系管理)、OA(办公)、SSO(系统基础)、SCM(进销存)、HR(人力资源)、FA(财务)、EM(企业管理)、WF(工作流)。
OA、SSO、HR、EM几个模块的ER关系如下：
![实体关系图（基础信息部分）](https://github.com/wg84cn/blog/blob/master/assets/img/ER-Design-sso.png)
从图中可以看出，核心实体有3个：sso_user、sso_company、sso_parame。