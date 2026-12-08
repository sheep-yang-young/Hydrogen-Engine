# 公开技术架构

[返回项目概述](../README.zh-CN.md) · [English](architecture.md)

以下高层架构视图用于展示 Hydrogen Engine V1.0 的核心设计轮廓。这些视图并非完整的 C4 容器图或组件图，也不用于描述源码依赖关系、实际运行进程、通信链路或部署拓扑。

## 01 · 系统上下文

![系统上下文](../assets/architecture/01-system-context-zh.svg)

本视图明确区分了引擎边界与宿主应用边界。宿主集成者与扩展作者均为概念层面角色；图示并不意味着存在可公开获取的 SDK、成品软件或第三方扩展生态。

[PNG](../assets/architecture/01-system-context-zh.png) · [SVG](../assets/architecture/01-system-context-zh.svg)

## 02 · 逻辑架构

![逻辑架构](../assets/architecture/02-logical-architecture-zh.svg)

三大核心职责同属引擎的逻辑范畴：**Kernel** 提供插件运行基础，**World** 维护与演进世界状态，**Mind** 组织角色的自主行为。将 Kernel 置于底部仅用于凸显其基础支撑定位，不代表固定的调用层级。

[PNG](../assets/architecture/02-logical-architecture-zh.png) · [SVG](../assets/architecture/02-logical-architecture-zh.svg)

## 03 · 插件化架构

![插件化架构](../assets/architecture/03-plugin-architecture-zh.svg)

插件化是引擎的核心架构原则，由 Kernel 提供底层运行支撑。图中示意模块的数量与排布仅用于说明能力的模块化组合方式，不代表实际插件清单、具体接口规范或运行期拓扑。

[PNG](../assets/architecture/03-plugin-architecture-zh.png) · [SVG](../assets/architecture/03-plugin-architecture-zh.svg)

## 04 · World 与 Mind 的协作

![World 与 Mind 的协作](../assets/architecture/04-world-mind-zh.svg)

World 提供的世界状态为 Mind 的行为决策提供依据，Mind 则向 World 提交行动提议。行动提议并不等同于直接写入或修改世界状态。授权校验、决策机制、状态更新、持久化及消息时序等内部实现均不在此视图中展开。

[PNG](../assets/architecture/04-world-mind-zh.png) · [SVG](../assets/architecture/04-world-mind-zh.svg)

## 阅读边界

上述视图仅涵盖宏观职责划分与逻辑信息关系。持续演进的世界与角色自主行为属于持续探索的研究方向，不构成对完整产品功能或特定规模验证的承诺。内部技术细节、实际部署方案、开发接口与阶段性研究成果均不在本次公开展示范围之内。
