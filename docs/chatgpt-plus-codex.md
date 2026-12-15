---
title: ChatGPT Plus和Codex是什么关系？模型、额度与付费说明
description: 讲清ChatGPT Plus与Codex的关系，涵盖GPT-6.2 Astra与Sol、旧模型退役、Free和Go的使用条件、订阅额度和API计费。
keywords:
  - ChatGPT Plus和Codex的关系
  - Codex是什么
  - Codex要单独付费吗
  - Codex怎么用
  - ChatGPT Plus能用Codex吗
  - OpenAI Codex
  - Codex CLI
  - codex编程智能体
  - GPT-6.2 Sol
  - GPT-6.2 Astra
  - GPT-6 Luna
  - Codex IDE扩展
  - ChatGPT Plus充值
  - 国内开通ChatGPT Plus
  - 支付宝充值ChatGPT
  - ChatGPT代充
  - ChatGPT Plus订阅
tags:
  - ChatGPT Plus
  - Codex
  - OpenAI
  - AI编程工具
  - ChatGPT充值
---

# ChatGPT Plus和Codex是什么关系？模型、额度与付费说明

> **2026 年 12 月 13 日更新。** 模型开放范围和套餐权益以账号页面为准。

> **GPT-6.3 Astra 已于 12 月 11 日发布。** 新增原生音视频理解，Codex 和 Responses API 支持 Persistent 模式。Codex 用户可在应用的模型选择器或 CLI 的 `/model` 中查看是否已开放。 [发布详情、实测与 API 价格](https://notes.kamacoder.com/llm/news/gpt-6-3-astra.html)

**Plus包含Codex使用权益，但“Codex必须先买Plus”和“使用Codex永远不额外收费”都不准确。** 免费入口、订阅额度、额外credits和API认证需要分开看。

## Codex是什么？

Codex是OpenAI的编程智能体，可以读取项目、修改文件、运行命令和测试。桌面端、CLI、IDE和云端的执行环境不同：本地任务使用本机环境，云任务使用配置好的云环境，并非所有任务都在云沙箱里运行。

## Plus包含什么？免费账号能用吗？

Plus 包含 Codex 使用额度，支持桌面应用、CLI、IDE 扩展和符合条件的云端入口。Free 和 Go 用户也可在桌面应用中使用标准速度的 GPT-6 Luna，具体取决于开放进度。 [官方套餐说明](https://learn.chatgpt.com/docs/pricing)

| 使用方式 | 费用关系 |
| --- | --- |
| ChatGPT账号登录 | 使用套餐对应的模型与用量 |
| 购买额外credits | 按账号支持的规则扩展用量，可能额外付费 |
| API Key认证 | 按API账单计费，不是扣订阅内的API余额 |

CLI和IDE支持ChatGPT登录或API Key认证；不能只凭“用了CLI”判断走哪条账单。

## Codex用哪些模型？

Plus 和 Pro 可在 Codex 应用和 CLI 中选用 **GPT-6.2 Sol** 和 **GPT-6.2 Astra**。Sol 适合日常编程、写作和多步骤任务，Astra 适合复杂工程。Luna 适合明确、重复的小任务。 [官方模型说明](https://learn.chatgpt.com/docs/models)

在 ChatGPT 中，Work 提供完整的 GPT-6.2 Astra 和 Sol 选项。日常对话的 Chat 入口使用自己的模型选择器。 [GPT-6.2 官方说明](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol)

### Plus用户能用GPT-6.1 Terra吗？

根据[10月26日官方更新](https://learn.chatgpt.com/docs/changelog)，Terra面向Plus、Pro、Business、Enterprise和Edu的Work/Codex开放，侧重图像理解、电脑操作和专业工作。已有Plus用户先查看当前入口与模型列表，无需仅为Terra再买一份订阅。

在ChatGPT桌面端或网页版Work的Advanced模型列表查看GPT-6.1 Terra；Work移动端也支持。具体可见性受账号、开放进度与工作区设置影响。模型可用与是否已授权浏览器、桌面和应用操作是不同条件。

在CLI中可用`/model`查看当前可选模型。模型切换不会自动授予文件访问、网络或其他执行权限。

## GPT-5.5还能在Codex里选吗？

GPT-5.5已于2026年10月14日从ChatGPT登录的Codex中退役；API和API Key认证会话不受这次退役影响。旧配置中固定使用该模型的，需要改成账号当前可用的模型。

### GPT-5.6 Sol 和 Terra 旧会话会怎样？

2026 年 12 月 2 日，Codex 已对大多数用户从模型选择器移除 GPT-5.6 Sol 和 GPT-5.6 Terra。已有会话可以继续使用。从 12 月 23 日起，在受影响会话里发送下一条消息时，Sol 会自动换成 GPT-6.2 Sol，Terra 会换成 GPT-6.1 Terra。 [官方退役安排](https://learn.chatgpt.com/docs/models)

## Plus的额度怎么计算？

任务复杂度、上下文、所选模型与运行方式都会影响消耗。Work与Codex共享相应用量，不能把套餐理解为固定次数的所有任务通票。到用量页看余额和重置时间，再决定等待重置、加购或升级。

Plus 为 20 美元/月，Pro 有 100、200、500 美元/月三档。Plus 和 Pro 用完套餐额度后均可加购 ChatGPT credits。Pro 200 美元档支持 GPT-6.2 Sol 的 Ultrafast，500 美元档还支持 GPT-6.2 Astra 的 Ultrafast。打开 CLI 的 `/status` 或账号用量页可查看当前额度。 [官方定价与用量](https://learn.chatgpt.com/docs/pricing) · [Pro 档位说明](./chatgpt-pro-recharge-guide.md)

符合条件的 Pro 用户还可激活 API credits 福利，额度发放到关联的 API 组织。ChatGPT、登录 Codex 的套餐用量，以及 API Key 认证的 Codex 费用均独立计算。 [API credits 官方规则](https://developers.openai.com/api/docs/guides/chatgpt-api-credits)

## 怎样开始使用？

1. 选择账号可用的Codex客户端或官方入口。
2. 确认使用ChatGPT登录还是API Key认证。
3. 查看当前模型和剩余用量，先完成一个小任务。
4. 需要更高权益时，再到官方套餐页比较升级选项。

## 国内付款怎么处理？

已有Plus时通常先登录验证权益，无需再买一份“Codex会员”。需要订阅可看国内充值教程。文中的[第三方卡密入口](https://payai.plus/)（如果无法访问网站，就开个🪜，如果还无法访问，可以尝试 🪜开全局）为独立服务，购买前应核对授权与到账条件，卡密属于第三方交付凭证。

## 常见问题

**Plus能用Codex，为什么还出现付费提示？**

检查是否耗尽用量、误选API认证，或正在使用需要额外credits的能力。不要直接重复购买订阅。

**第三方充值会改变Codex模型能力吗？**

判断依据是账号最终到账的套餐和实际权限，不是商家宣传的模型名称。应在官方产品内核验。
