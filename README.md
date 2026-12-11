---
domain: nlp
tags:
  - market-research
  - retail
datasets:
models:
license: Apache License 2.0
---

# 街研 Streetbrief

**面向小额餐饮创业者的 AI 周边市场调研工具**

输入一个经营位置，系统结合高德地点、公开网页证据和规则分析，生成可追溯的门店概况、经营方向建议与五级开店潜力判断。

[在线体验](https://www.modelscope.cn/studios/GoldenSky/streetbrief-market-research?mode=full) · [项目介绍文档](街研开店市场调研智能体_项目介绍文档.docx) · [工程复盘](docs/工程复盘与可复用经验.md)

[![CI](https://github.com/Huangth310/streetbrief-market-research/actions/workflows/ci.yml/badge.svg)](https://github.com/Huangth310/streetbrief-market-research/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-2f6f64)
![React](https://img.shields.io/badge/React-18-246f73)
![License](https://img.shields.io/badge/License-Apache%202.0-d96347)

## 项目简介

餐饮创业者在选址时通常要同时查看地图、点评页面、价格信息和周边设施。信息分散，公开资料也不等于真实客流或销量。街研把这一过程整理成一条可复核的分析链：

```text
输入位置 -> 获取公开事实 -> 筛选同类门店 -> 关联证据 -> 计算方向优先级 -> 生成经营建议
```

报告始终区分事实、代理观察、分析推断和经营建议。缺少资料时显示“未获取”，不生成真实客流、销售额、销量或利润数字。

## 核心能力

- **两种调研模式**：已指定品类时分析该方向的竞争现状；未指定品类时比较五类方向并给出优先验证建议。
- **真实公开数据**：后端调用高德 Web 服务和 Tavily，服务不可用时回退确定性规则，不把演示数据冒充实时结果。
- **证据可追溯**：每项关键结论关联证据编号，可查看原始摘要、来源、采集时间和数据层级。
- **经营分析**：结合供需平衡、人群匹配、场景多样性、差异空间与证据可信度，生成 1 至 5 级开店潜力。
- **地图交互**：支持门店选择、按钮缩放、800 米、1.5 公里和 3 公里范围筛选。
- **行动建议**：输出定位、产品、价格、时段、渠道五类动作，并给出可在一周内记录的观察指标。
- **一页分析**：适合浏览器打印或保存为 PDF，便于讨论和归档。

![街研调研流程](docs/assets/workflow.png)

## 技术架构

项目采用同源部署的模块化单体结构。一个 Node.js 服务同时托管前端静态资源和 API，外部密钥不会进入浏览器。

![街研总体技术架构](docs/assets/architecture.png)

| 层 | 技术与职责 |
| --- | --- |
| 前端 | React 18、TypeScript、Vite、Leaflet；页面状态、地图与报告交互 |
| API | Express；参数校验、限流、缓存、静态托管与安全响应头 |
| 数据源 | 高德 Web 服务；地址、周边门店、学校、办公与住宅地点 |
| 公开网页 | Tavily；菜单、价格、营业时间和公开活动线索 |
| 模型 | 兼容 OpenAI 协议的模型接口；只在证据范围内组织分析语言 |
| 输出 | 统一 `Report` 数据对象；门店、证据、排序、潜力与建议 |

## 算法设计

经营方向排序不使用“门店越多越好”的线性规则。门店过少可能意味着需求尚未被验证，门店过多可能意味着竞争拥挤。当前模型分别计算：

| 信号 | 作用 |
| --- | --- |
| 人群匹配 | 学校、办公、住宅地点与不同餐饮业态的匹配程度 |
| 竞争平衡 | 3 至 5 家进入可比较区间，数量继续增加会提示竞争压力 |
| 场景多样性 | 周边地点类型和资料完整度是否支持多个消费时段 |
| 差异空间 | 同类门店是否同质，是否存在可比较的价格信息 |
| 证据可信度 | 公开资料是否足以支撑当前建议 |

系统先形成方向排序，再计算所选方向的五级开店潜力。大模型不参与计数、排序和评分；当模型输出缺少证据或包含无来源数字时，系统回退到确定性规则。

## 技术栈

- React 18
- TypeScript
- Vite 6
- Leaflet / React Leaflet
- Node.js 20+
- Express 4
- Vitest

## 本地运行

```bash
pnpm install
Copy-Item .env.example .env.local
pnpm dev
```

默认访问 `http://localhost:4173`。未配置外部密钥时使用内置演示数据，演示状态会在报告中明确标记。

启用实时分析时，在 `.env.local` 中设置 `VITE_DEMO_MODE=false`，并配置高德 Web 服务密钥。模型和公开网页检索为可选项。

### 服务端环境变量

| 变量 | 是否必需 | 用途 |
| --- | --- | --- |
| `AMAP_WEB_SERVICE_KEY` | 实时数据必需 | 地址解析、周边门店与地点检索 |
| `LLM_BASE_URL` | 可选 | 兼容 OpenAI 协议的模型地址 |
| `LLM_MODEL` | 可选 | 模型名称 |
| `LLM_API_KEY` | 可选 | 模型密钥 |
| `SEARCH_API_URL` | 可选 | 公开网页检索地址，默认使用 Tavily |
| `SEARCH_API_KEY` | 可选 | 公开网页检索密钥 |
| `PORT` | 可选 | 服务端口，默认 `8787` |

密钥只放在服务端环境变量中，不要写入任何 `VITE_` 变量，也不要提交 `.env.local`。

## API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/health` | 服务状态、依赖开关和模型信息 |
| `POST` | `/api/geocode` | 地址解析与邻近地点回退 |
| `POST` | `/api/analyze` | 生成完整市场调研报告 |

`/api/analyze` 接收：

```json
{
  "address": "中山大学珠海校区东门",
  "mode": "targeted",
  "category": "coffee"
}
```

`mode` 可取 `targeted` 或 `discover`。`category` 在 `discover` 模式下省略。

## 可靠性设计

- 同一地址、模式和品类缓存 30 分钟，降低重复外部请求。
- API 与分析接口分别限流，防止公开演示额度被异常消耗。
- 地图、搜索、模型和前端请求分别设置超时。
- 500、502、503、504 和短暂网络错误自动重试一次。
- 首页禁止缓存，构建资源使用内容哈希和长期缓存。
- 实时、缓存、演示三种数据状态在界面中明确区分。

## 测试与构建

```bash
pnpm test
pnpm build
```

当前包含 20 项自动化测试，覆盖地址回退、品类互斥、潜力映射、机会分类和证据引用等规则。GitHub Actions 会在每次推送到 `main` 时运行同一组检查。

## 部署

当前公开体验地址：

**<https://www.modelscope.cn/studios/GoldenSky/streetbrief-market-research?mode=full>**

生产构建会读取 `.env.production`，关闭演示模式并以同源方式调用 API。仓库包含 `Dockerfile` 和 `render.yaml`，可部署到 ModelScope、Render、Railway、Zeabur 或其他支持 Node.js 或 Docker 的平台。

## 项目文档

- [项目介绍文档](街研开店市场调研智能体_项目介绍文档.docx)：产品、算法、架构、部署与验收
- [工程复盘与可复用经验](docs/工程复盘与可复用经验.md)：架构取舍、问题档案和后续项目检查清单
- [需求与技术方案](开店市场调研智能体_需求与技术方案.docx)：早期需求与设计过程

## 已知边界

- 公开数据无法证明真实客流、销售额、销量、利润率和人口占比。
- 地图可能没有单独收录校园门、建筑入口或小型商户，此时会明确提示使用邻近地点。
- 方向排序是公开资料驱动的首轮验证建议，不是统计意义上的销量预测。
- 当前使用进程内缓存和限流，扩展为多实例部署时需要共享缓存与网关限流。

## License

Apache License 2.0
