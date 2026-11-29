# AGENTS.md — ai-elder-companion 仓库边界（对任何在此仓库工作的 AI agent 强制生效）

## 0. 使命与非目标

小暖：AI 外呼陪伴老年人系统（M2 试点工作台）。陪伴与风险预警，**不做医疗诊断**。
代码在 `app/`；非目标：无同意不外呼；不替代人工危机干预。

## 1. 硬约束（不可协商）

1. **无同意不外呼、无授权不录音**：consent.recording=False 的老人禁止录音链路。
2. 风险双通道：实时规则词表（含方言）+ 呼后 LLM 结构化抽取；橙/红级走人工升级链，

   不得依赖模型单点判断；风险词表不得由 AI 自行删改。

3. 医学/健康内容仅提醒与转介，不做诊断；危机话术走固定安全模板。
4. 记忆内容脱敏存储；台账/工单可审计。
5. 默认 MockLLM/MockGateway 离线可跑；真实语音引擎必须满足通话中可调 TTS 语速/音量/VAD。
6. 首启强制口令（无默认 admin）；secrets 不进 DB/仓库（.secrets.json gitignored）。

## 2. 风险分层（人参与边界）

| 层 | 变更类型 | 门禁 | 人 |
|---|---|---|---|
| L0 | 话术片段（方言×适老变体）、文档、新增场景卡 | demo+20 卡门禁+40 测试 | 自动合并 |
| L1 | 编排/策略/记忆逻辑 | 全绿 | 异步审证据 |
| L2 | 风险规则、同意/录音边界、升级链、**本文件** | — | 必须人审 |

## 2.5 Ask-first（先问人，再动手）

以下变更无论层级，必须先问人并获同意再动手：新增依赖（运行时/开发）；DB schema/迁移；
CI/发布配置；评测基线/阈值/judge 校准种子；新增外部写操作；放宽硬约束或修改本文件。
L2 变更还必须先填 `docs/specs/TEMPLATE.md`（一页纸规格，人写意图与验收，批准后才动代码）。

## 3. 变更流程（每次迭代必须走）

1. 读本文件。2. 检索 docs/decisions/ + app/eval/cards.json 失败卡。
3. 提案 = 代码 + 场景卡同一提交。4. 跑门禁（§6）。5. 按 §2 路由。
6. 回写：新决策→ADR；新坑→§5；失败→场景卡。

## 4. 沉淀地图

- `docs/decisions/`：架构决策；根目录中文方案文档：按需检索。
- `app/config/`：策略包/话术/风险规则（数据即边界，改动走门禁）。
- `app/eval/cards.json` + `app/tests/test_m2.py`：可执行边界。
- `docs/specs/`：一页纸需求规格（L2 强制；人写意图+验收，agent 写实现+回归）。
- `docs/badcases/`：人工纠正 → 候选评测用例回流（模板见 docs/badcases/TEMPLATE.md）。

## 5. 坑（已知误导点）

- live API 测试（TestLiveAPI）需要先起服务：XIAONUAN_ADMIN_PASSWORD +  fresh DB；

  本地 .secrets.json 可能让测试走真实 LLM 变慢，CI 用 XIAONUAN_FORCE_MOCK=1。

- 风险抽取 LLM 通道现取 state.risk_hint；产品化要呼后全文抽取，别把 hint 当最终结论。
- app/ 下 fix_*/patch_*/probe_* 是历史开发脚本，不是产品代码；不要在其上迭代。
- 数据库临时文件（*.db-shm/-wal）与录音不入库（.gitignore 已覆盖）。

## 6. 验证命令

```bash
cd app
pip install -r requirements.txt
python -m xiaonuan.demo                 # 离线演示
python eval/run_eval.py                 # 20 场景卡门禁
python -m pytest tests/test_m2.py -q    # 40 项（live 用例需先起服务，见 CI）
```
