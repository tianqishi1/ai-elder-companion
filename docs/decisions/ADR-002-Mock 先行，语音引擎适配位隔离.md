# ADR-002: Mock 先行，语音引擎适配位隔离

- 状态: 已采纳
- 日期: 2026-11-29（沉淀自既有设计与实现）

## 背景

语音引擎选型未定（声网 vs FreeSWITCH+ASR+TTS）。

## 决策

MockLLM/MockGateway 离线全链路；VoiceGateway 适配位隔离，硬性验收=通话中可调语速/音量/VAD。

## 理由

链路与门禁先行验证，引擎可替换。

## 演进

接真实引擎不改 orchestrator 契约。
