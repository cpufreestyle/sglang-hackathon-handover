# 「Build on SGLang」黑客松 · 项目交接文档

> 交接人：MichaelQiu（队员）　|　更新：2026-12-15　|　状态：报名完成，选题已定，进入赛前准备
> 面向对象：接手本项目的队长 / 队友 / 未来的自己

---

## 1. 赛事速览

| 项 | 内容 |
|---|---|
| 赛事 | 「Build on SGLang」7 天线上黑客松（SGLang × Datawhale 主办，AMD 算力，魔搭技术支持） |
| 报名窗口 | 2026.12.12 – **2027.01.04 24:00**（截止后锁队：不能换队 / 换队长 / 解散重组） |
| 比赛 | 2027.01.11（开赛发算力）– 01.17（路演颁奖）；**提交截止 01.15 24:00**（算力同步释放清空） |
| 算力 | 每队独占 1 张 AMD Radeon PRO W7900D（48GB），发到**队长的 ADP 账号**，1/11–1/15 全天可用 |
| 推荐模型 | Qwen4-35B、DaisyRose-27B（魔搭下载，量化后单卡部署） |
| 环境基准 | AMD 统一 SGLang 镜像（方向二 Dockerfile 必须 `FROM` 该镜像并写明 digest） |
| 硬红线 | 评审在**断网机器**上跑一键启动脚本；模型推理由自建 SGLang 服务完成；**离线跑不起来 = 不进评审** |
| 评分 | 用户价值 35% · 完成度 30% · 创意 20% · 推理优化 15%（方向二可选，不做计 0） |
| 奖金 | 共 2.9 万 + RX 9070 XT 显卡 ×2；另有最佳应用奖 / 人气奖；完赛发联合证书 |

## 2. 队伍信息（接手人补齐）

- 队名 / team_id：＿＿＿＿（组队成功后生成，群昵称要改成 `team_id-姓名`）
- 队长：＿＿＿＿（其 ADP 账号 = 算力发放依据；1/4 后不可换）
- 成员：＿＿＿＿
- 我的角色：**队员**（ADP ID 用于证书与 AMD 积分；不承担领算力操作）

## 3. 选题结论（已定）

### 3.1 主选：blocktown（方向一 · Agent / 垂类应用）

仓库：https://github.com/cpufreestyle/blocktown（Lua + Python，308 文件，最后 push 2026-08-30）

**为什么是它**

- `lb_pkg/llm.py:127-131`：`_post_chat()` 已是 OpenAI 兼容客户端（`base_url + /chat/completions`）——把 30+ 云端服务商收敛为指向自建 SGLang 的单一 `base_url`，即完成赛题核心动作。
- 同文件具备 Agent 全要素：`parse_llm_json`(:255) 结构化解析、`call_llm_chat`(:186) 带 history、`cmds_to_blocks`(:346)/`blocks_to_lua`(:634) 自然语言→受限 JSON 指令→方块世界执行。
- `ai_town/`：6 个有记忆 / 反思 / 每日计划的 NPC；`AGENTS.md` 齐备。
- 叙事顺：48GB 卡解决「原本要 30+ 个云端模型」的依赖，从「必须联网」变成符合断网评测。
- 创意点对准评分表：结构化输出 + 工具调用（27 种形状命令），非通用对话套壳。

**赛前必做（按风险排序）**

1. Clone 后先跑通 `lb_pkg/server.py`：仓库 4 个多月未动，先复活再谈改造。
2. 新增 Dockerfile（方向一可不用统一镜像，做方向二则必须 `FROM` 统一镜像并写 digest）。
3. 新增**断网可运行的一键启动脚本**（比赛硬性要求，现在没有）。
4. LLM 配置切换：`.env.example` 增加 `SGLANG_BASE_URL` / `SGLANG_MODEL`；删掉多服务商分支与 API key 依赖。
5. JSON 输出稳定性：`parse_llm_json` 加重试 / 温度约束；用 Qwen4-35B 或 DaisyRose-27B 实测指令遵循。
6. 显存预算：27B/35B 量化模型 + `--max-model-len` 显式设置（勿用默认，防 OOM）；视觉 refine 链路（`image_data_url`）确认 SGLang 多模态支持，不支持就砍。
7. 说明文档如实标注「赛前已有部分」——评审只看赛期 5 天新增。

### 3.2 备选：stock-crewai（接入成本最低的对照组）

仓库：https://github.com/cpufreestyle/stock-crewai

- `agents/llm.py:30-42`：CrewAI `LLM(model="openai/...", api_key, base_url)`，改 2 个环境变量即接 SGLang；8 个 agent（researcher / risk_manager / trader / backtest / performance_auditor…）已成体系。
- 硬伤：`market_watcher` / `sentiment_agent` 依赖联网行情 → 断网跑不起来。若启用，必须改为本地历史数据回放。

### 3.3 工具链（方向二 15 分用，不单独立项）

- **spark-monitor**：https://github.com/cpufreestyle/spark-monitor —— 已支持 vLLM / SGLang / llama.cpp / ds4 四后端 + AMD 主机（`rocm-smi`），含 `DOCKER_SGLANG_GUIDE.md`、`deploy_sglang_docker.sh`、`scripts/benchmark_vllm_vs_sglang.py`、显存 guard、149 项 pytest。`bench_serving` 自测台直接用。
- **amd-modelscope-lab**：https://github.com/cpufreestyle/amd-modelscope-lab —— AMD Model API benchmark notebook，量化格式验证热身。
- 提交有效 issue / PR 有加分：`llm-scheduler` 仅有 `pkg/backend/vllm.go`，给 SGLang 补后端是顺手候选。

### 3.4 已排除

- emwstudio/*（非本人仓库，VoxEMW 分析作废）
- hermes-agent / GenericAgent / browser-use / Pixelle-Video：fork 或上游项目，赛期新增边界难划
- visionlink-android / zhumang-wizard / aiui-voiceprint：端侧或厂商平台路线，吃不到这张 48G 卡
- fleet-kit / llm-scheduler / hybrid-gpu-scheduler / gpu-governor：周边工具，仅作方向二弹药

## 4. 已完成事项

| 事项 | 状态 |
|---|---|
| 报名信息收集表（xlsx，含完整性自检公式） | 已建，队伍信息待队长补齐 |
| 钉钉待办 ×6（ADP 注册 / 核对报名表 / 确认报名成功 / 读开赛教学 / 断网自测 / 备份） | 已建，2 条紧急项带提前 2h 提醒 |
| 钉钉日程 ×7（锁队核对 / D1 开赛 / 答疑×2 / D4 备份 / 提交截止 / 路演占位） | 已建，均设为「空闲」不占忙闲 |
| 仓库选型分析（110 个公开仓库 → 3 个候选） | 本文档 §3 |
| GitHub 推送 | 待授权（见 §7） |

## 5. 赛前时间线（队员视角）

| 日期 | 动作 |
|---|---|
| 12/16 前 | 注册 ADP 国内站（https://developer.amd.com.cn/?source=ePa621OIL），ADP ID 发队长 |
| 1/2 前 | 核对魔搭报名表中本人 ADP ID / 邮箱 / 手机号无误 |
| 1/4 24:00 | 报名截止锁队；当天发资格核验结果，之后留意【报名成功】邮件 |
| 1/4–1/11 | 读随邮件发的《算力使用教程》与 1/4 前发布的《开赛教学》（统一镜像 / 量化格式 / benchmark 脚本） |
| 1/8–1/10 | blocktown 复活 + SGLang 接入 spike + 断网一键脚本雏形（赛前能做的都做完，赛期 5 天留给新增） |
| 1/11 | 队长领算力；全队配环境、跑通小模型、打卡；20:00–22:00 直播答疑 |
| 1/14 | 代码全 push + 权重备份到实例之外 |
| 1/15 24:00 | 提交：代码仓库与评审 commit、90 秒演示视频、说明文档（含一键启动脚本）、（方向二）Dockerfile + 权重 |
| 1/17 | 入围则路演：5 分钟展示 + 3 分钟问答（断网机器上跑） |

## 6. 链接清单

| 用途 | 链接 |
|---|---|
| 魔搭报名 / 提交 | https://modelscope.cn/events/451 |
| 赛事官网 | https://zero-to-sglang.datawhale.cc/ch/hackathon/ |
| 完整规则 | https://zero-to-sglang.datawhale.cc/ch/hackathon/rules |
| 算力须知 | https://zero-to-sglang.datawhale.cc/ch/hackathon/compute |
| ADP 注册 | https://developer.amd.com.cn/?source=ePa621OIL |
| 赛事群二维码 | https://zero-to-sglang.datawhale.cc/hackathon/wecom-qr.png |
| 主选仓库 | https://github.com/cpufreestyle/blocktown |
| 备选仓库 | https://github.com/cpufreestyle/stock-crewai |
| 工具链 | https://github.com/cpufreestyle/spark-monitor · https://github.com/cpufreestyle/amd-modelscope-lab |

## 7. 未决事项

1. **GitHub 推送授权**：本环境无凭证。可选：a) 提供仅授权目标仓库 Contents 读写、短有效期的 fine-grained PAT；b) 我把文件备好，由你本地 `git push`。
2. 队名 / team_id / 队长人选 → 组队后回填 §2。
3. 《开赛教学》与 benchmark 脚本 1/4 前发布，量化格式确认后回填 §3.1 第 5–6 条。
