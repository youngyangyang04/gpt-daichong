---
title: 「亲测有效」国内如何使用 GPT-6.3 Astra？ChatGPT PLUS/Pro 开通条件（2026）
description: 国内读者使用 GPT-6.3 Astra 的两种方式。已有 ChatGPT 账号可检查会员资格、查看 Plus 或 Pro 充值教程并在 Work 或 Codex 选模型。需要把 Astra 接入程序，可用 APIDock 的 Base URL、独立 API Key 和模型 ID 跑通 Chat Completions。
keywords: [国内如何使用 GPT-6.3 Astra, ChatGPT-6.3-Astra, GPT-6.3 Astra API, GPT-6.3 Astra 中转, ChatGPT 充值, ChatGPT Work, Codex, APIDock]
tags: [GPT-6.3 Astra, ChatGPT, Codex, API 中转, 使用教程]
---


# 国内如何使用 GPT-6.3 Astra？ChatGPT 会员充值、Codex 教程

::: tip 国内安全充值ChatGPT会员

国内没有海外信用卡，又想开通ChatGPT Plus/Pro会员体验新模型，可以直接看这篇：[ChatGPT充值方法推荐：国内开通Plus/Pro怎么选？](../../ai/chatgpt/recharge.md)
:::

想用 [GPT-6.3 Astra](./gpt-6-3-astra.md)，先想清楚你要在哪用。想在 ChatGPT 里传文件、继续对话，或用自己的账号登录 Codex，就走会员路线。想把模型接进脚本、客户端或自己的产品，就走 API 路线。

截至 **2026 年 12 月 14 日**，中国大陆未列入 OpenAI 公布的 ChatGPT 和官方 API 支持地区。充值只处理付款和订阅，账号能否登录、模型是否开放，仍取决于服务地区、账号和工作区。

| 你的需求 | 入口 | 怎么计费 |
| --- | --- | --- |
| 用自己的 ChatGPT 账号在官方界面使用 | ChatGPT Work 或 Codex | ChatGPT 会员与套餐内用量 |
| 在代码或兼容客户端里调用 Astra | APIDock 的 OpenAI 兼容 API | 中转平台按 API 用量扣费 |

## 方法一：有自己的 ChatGPT 账号，在 Work 或 Codex 选 Astra

### 第一步：确认账号和套餐

用自己的账号登录 ChatGPT，先确认能打开 **Work**，再到账号设置确认当前套餐。

OpenAI 把 GPT-6.3 Astra 分批开放给合资格的 **Plus、Pro、Business、Enterprise 和 Edu** 账号。个人用户可以先看 Plus 是否够用，用量持续不够再考虑 Pro。团队、企业和学校账号还要看工作区管理员有没有开放模型。

如果账号能正常用，只有付款卡住，可以看 **[ChatGPT Plus／Pro 代充与续费教程](../../ai/chatgpt/recharge.md)**。里面有我们的代充入口、卡密操作和售后说明，价格和库存以下单页为准。

![ChatGPT会员充值套餐示例](https://file1.kamacoder.com/i/web/20261207154719.jpg)

付款前核对要续费的账号和套餐，按页面说明在自己的浏览器操作。账号密码、邮箱验证码和登录 Session 都属于敏感凭据，别发给客服或放进聊天截图。

### 第二步：在对应入口选模型

1. **ChatGPT Work**。从界面进入 Work，新建对话，在输入框附近打开模型选择器，选 **GPT-6.3 Astra**。
2. **Codex 桌面端**。用同一个 ChatGPT 账号登录，打开项目，在任务输入框附近的模型菜单选择 **GPT-6.3 Astra**。
3. **Codex CLI**。用 ChatGPT 账号登录时，先用 `codex --version` 确认版本至少是 **0.177.1**。进到会话后输入 `/model`，从列表里选择 **GPT-6.3 Astra**。

如果普通 Chat 的模型列表里找不到 Astra，先去 **Work 或 Codex** 看。老会话也可能仍在用 6.2，开个新任务再检查一次模型名。安装和登录的完整步骤见[国内如何使用 ChatGPT、Codex](../../ai/chatgpt/use-chatgpt-codex.md)。

第一次试 Work，可以让 Astra 把两份公开文档里的相同条款放进一张表。看到音视频附件入口时，也可以传一小段录屏，请它给出操作顺序和时间戳，再回看原片核对。

### Codex需要海外手机号吗？

不要把“手机号验证”和“会员充值”混成一件事。

具体是否要求额外验证，以注册或登录页面的提示为准，不能承诺某个账号一定需要或一定不需要。

如果不能解决海外手机号认证，往下看第三步：

## 方法二：通过API接入代码和工具

这种方式不需要有 ChatGPT账号，更不用 海外手机号认证。

如果你的需求是调用模型写脚本、接入客户端，或者搭建自己的 Agent 工作流，可以考虑 API。

可以使用[中转服务](https://apidock.ai/)

![](https://file1.kamacoder.com/i/web/20261024114537.jpg)

这里有[一键配置](https://apidock.ai/docs/apidock-easy-install)

第一次使用时先完成一个最小测试：

1. 在平台后台核对模型列表、价格和计费规则；
2. 创建独立 Token，发一个简单请求；
3. 核对返回内容、Token 用量和扣费记录；
4. 确认兼容性和费用符合预期，再接入正式项目。

第三方平台的模型、价格和可用性以实际页面和调用结果为准，不要只改一个模型名，就默认获得了对应模型的能力。


