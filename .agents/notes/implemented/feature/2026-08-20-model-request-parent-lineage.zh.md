# Agent Note: 模型请求的父会话谱系

Status: implemented

[English](2026-08-20-model-request-parent-lineage.md) | 中文

## Problem

会话型子智能体会持久化其直接 `parentSession`，但 agent loop 的模型请求过去只携带子会话 `sessionId`。网关可以让每个子会话保持亲和性，却无法在不读取 harness 持久化数据的情况下重建根／子拓扑，也无法把子会话推理归因到所属轨迹。

## Decision

`GenerateOptions` 在 `sessionId` 旁新增可选的 `parentSessionId`。Agent loop 在每个普通请求中从同一个持久 Session header 推导这两个值，compaction-basic 的辅助摘要请求也采用相同规则。根会话会省略父身份；手工构造的直接调用也会省略，除非调用方显式提供。

DeepSeek 直接适配器会在该值存在时，通过模型不可见的 `x-deepseek-harness-parent-session-id` 发送它，并继续发送已有的 `x-deepseek-harness-session-id`。适配器不会推断谱系、修改请求正文或读取环境中的 agent 状态。接收网关仍负责决定是否以及如何使用这些元数据。

## Alternatives considered

- **从会话标识符推断谱系。** 会话 id 是不透明值，不包含稳定层级；解析它们会制造虚假的契约。
- **把所有子会话都路由到根会话 id。** 这样会抹去每个子会话的亲和性，并使并发子请求无法区分。
- **让适配器查询 agent registry。** 直接调用和辅助 LLM 调用在 agent loop 之外也合法。把谱系放入 `GenerateOptions` 可以保留适配器边界，并让传输事实显式且可测试。

## Verification

Agent-loop 测试会创建一个会话型子智能体，并固定其适配器接收到的精确子会话和父会话 id。DeepSeek 适配器测试固定两个原生传输标头。现有根请求和直接调用测试继续验证父会话标头被省略。

## Consequences

网关无需检查模型可见内容或 harness 存储，即可重建直接的 DSH 轨迹谱系；根请求和独立请求仍保持旧的传输形态。`GenerateOptions` 增加一个传输元数据字段，其他适配器可以在获得具体宿主契约前继续忽略它。
