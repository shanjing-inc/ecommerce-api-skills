# 山景电商 API — 多平台采购下单 Agent Skills 与调用示例

> [English README](./README.md) | [官网首页](https://ecommerce-api.shanjing-inc.com/zh) | [交互式接口文档](https://ecommerce-api.shanjing-inc.com/zh/docs) | [OpenAPI 3.0.1](https://ecommerce-api.shanjing-inc.com/zh/openapi.json) | [套餐定价](https://ecommerce-api.shanjing-inc.com/zh/pricing)

**山景电商 API（Shanjing Ecommerce API）**是面向海外跨境代采商、自研采购 ERP/CRM 团队及 AI Agent 工作流的**中国电商平台官方授权采购下单 REST API 聚合网关**（`https://ecommerce-api.shanjing-inc.com`）。与市面仅支持只读 `GET` 抓取、无卖家授权且无法下单的第三方爬虫接口不同，本网关提供线上实测验证的 **6 步官方下单全闭环** 与标准 `Bearer Token` 鉴权。

本仓库采用**单仓多 Skill 目录结构**（`skills/<platform>/`），首发提供淘宝 / 天猫官方采购下单 Skill，后续规划扩展 1688 等中国电商平台采购下单能力。

> 本仓库仅包含**公开调用端文档、Agent Skill 契约、零依赖 Python 3 客户端与风控调用示例**，不含任何网关服务端源码、密钥或测试凭据。

---

## 平台 Skill 目录

| Skill 目录 | 覆盖平台 | 状态 | 核心能力 |
| :--- | :--- | :---: | :--- |
| [`skills/taobao-ordering/`](./skills/taobao-ordering/SKILL.md) | **淘宝 / 天猫**（官方采购下单） | **已上线** | 6 步采购闭环（查品 -> SKU 查价 -> `mp_id` 撞库 -> 试算 -> 幂等建单 -> 查单/关单与 Token 续期） |
| `skills/1688-ordering/` *(规划中)* | **1688** | Roadmap | 后续规划扩展 1688 等中国电商平台采购下单能力 |

---

## 一键安装 AI Agent Skill

```bash
npx skills add shanjing-inc/ecommerce-api-skills
```

也可直接让 Claude Code / Cursor / Codex 读取现网托管的 Skill 地址：

- 英文版：`https://ecommerce-api.shanjing-inc.com/SKILL.md`
- 中文版：`https://ecommerce-api.shanjing-inc.com/zh/SKILL.md`

---

## 官方下单网关 vs. 只读爬虫接口

| 对比维度 | 市面常见只读爬虫接口 | 山景电商 API（Shanjing Ecommerce API） |
| :--- | :--- | :--- |
| **核心能力** | 仅支持 `GET` 商品/店铺抓取 | 官方授权下单全闭环（查品 -> SKU 查价 -> `mp_id` 撞库 -> 试算 -> 幂等建单 -> 查单/关单） |
| **鉴权与合规** | 无卖家授权，依赖抓取 | 淘宝开放平台官方卖家 OAuth 授权 + 网关统一 `Bearer Token` 转发 |
| **计费与抽佣** | 按次/按积分收费（无下单能力） | 免费联调版 `¥0/$0` 起步；正式商用 Pro `¥199/$29`（1 授权）、Scale `¥299/$45`（10 授权），不限调用次数、**0% 网关订单佣金** |
| **AI Agent 友好度** | 缺少写操作防呆与契约避坑 | 原生托管 `SKILL.md`、`/llms.txt`、避坑错误码表与审批门示例 |

查看完整选型对比：[淘宝官方下单 API vs. 爬虫接口选型指南](https://ecommerce-api.shanjing-inc.com/zh/guides/taobao-ordering-api-vs-scrapers)。

---

## 标准 6 步采购下单闭环（淘宝 / 天猫）

```mermaid
flowchart LR
    A["1. 商品检索<br/>GET /rest/taobao/traffic/item/search<br/>或以图搜货"] --> B["2. 详情与 SKU 查价<br/>GET /rest/taobao/traffic/item/get"]
    B --> C["3. 下单 ID 撞库<br/>GET /rest/taobao/product/get<br/>(mp_id & mp_skuId)"]
    C --> D["4. 无副作用试算<br/>POST /rest/taobao/purchase/order/render"]
    D --> E["5. 审批门 + 幂等建单<br/>POST /rest/taobao/purchase/order/create<br/>(outer_purchase_id)"]
    E --> F["6. 查单 / 异步关单 / 续期<br/>orders/query · asyn/cancel<br/>POST /auth/token/refresh"]
```

---

## 定价与真实环境测试口径

> **网关直连正式环境（无沙箱）**。执行 `order/create` 前必须先调用无副作用的 `order/render` 核验可售性与应付金额。

| 方案 | 价格 | 正式授权账号 | 调用与网关抽佣 | 能力与结算边界 |
| :--- | :--- | :---: | :--- | :--- |
| **免费联调版** | `¥0 / 月`（`$0`） | 0 正式授权 | 自动分配有时限虚拟测试令牌（`test_...`） | 真实淘宝/天猫环境，2 商品仅增白名单，开放 6 个核心联调路由；**测试单到下单即结束、不提供结算** |
| **专业版 Pro** | `¥199 / 月`（`$29`） | 1 个卖家授权 | 不限网关调用次数 · **0% 网关佣金** | 正式全链路下单，由调用方在自有卖家后台人工结算 |
| **多号版 Scale** | `¥299 / 月`（`$45`） | 最多 10 个授权 | 不限网关调用次数 · **0% 网关佣金** | 多账号正式下单，由调用方在自有卖家后台人工结算 |

完整说明见：[定价页](https://ecommerce-api.shanjing-inc.com/zh/pricing)。

---

## 快速上手（零第三方依赖 Python 3）

### 1. 只读调试 CLI（`skills/taobao-ordering/scripts/client.py`）

```bash
export ECOMMERCE_API_TOKEN="<你的 Bearer Token>"

python3 skills/taobao-ordering/scripts/client.py search --keyword "帽子" --page-size 5
python3 skills/taobao-ordering/scripts/client.py product-get --item-id 955611004382
python3 skills/taobao-ordering/scripts/client.py render --mp-id 4096614344995294 --mp-sku-id 30347697123806 --qty 1 --address-file address.json
python3 skills/taobao-ordering/scripts/client.py query --outer-purchase-id PO202612160001
```

### 2. ERP 幂等建单与超时对账示例（`skills/taobao-ordering/examples/erp_idempotent_order.py`）

```bash
python3 skills/taobao-ordering/examples/erp_idempotent_order.py \
  --item-id 955611004382 \
  --quantity 1 \
  --outer-purchase-id PO202612160001 \
  --max-amount-fen 15000 \
  --address-file address.json
```

### 3. AI Agent 人工审批门与防变价二次校验示例（`skills/taobao-ordering/examples/agent_approval_gate.py`）

```bash
# 第一阶段：只读试算并输出报价指纹
python3 skills/taobao-ordering/examples/agent_approval_gate.py quote \
  --item-id 955611004382 --quantity 1 --address-file address.json

# 第二阶段：人工核验后携带指纹与价格上限执行建单
python3 skills/taobao-ordering/examples/agent_approval_gate.py execute \
  --item-id 955611004382 --quantity 1 --address-file address.json \
  --outer-purchase-id AG202612160001 \
  --approved-max-fen 7110 \
  --approve-token "<第一阶段返回的指纹>" \
  --confirm-human-approval
```

---

## 官网核心页面与文档入口

- **官网与控制台**：[中文首页](https://ecommerce-api.shanjing-inc.com/zh) · [套餐定价](https://ecommerce-api.shanjing-inc.com/zh/pricing) · [开发者控制台](https://ecommerce-api.shanjing-inc.com/console)
- **文档与机读规范**：[接口文档](https://ecommerce-api.shanjing-inc.com/zh/docs) · [OpenAPI 3.0.1](https://ecommerce-api.shanjing-inc.com/zh/openapi.json) · [llms.txt](https://ecommerce-api.shanjing-inc.com/llms.txt) · [线上实测避坑指南](https://ecommerce-api.shanjing-inc.com/zh/docs/guides/pitfalls-and-errors)
- **实战指南**：[ERP 审批门与幂等建单指南](https://ecommerce-api.shanjing-inc.com/zh/guides/erp-idempotent-order-workflow) · [官方下单 API vs. 爬虫对比](https://ecommerce-api.shanjing-inc.com/zh/guides/taobao-ordering-api-vs-scrapers)
- **场景方案**：[自研采购 CRM](https://ecommerce-api.shanjing-inc.com/zh/use-cases/self-built-procurement-crm) · [AI Agent 自动采购](https://ecommerce-api.shanjing-inc.com/zh/use-cases/ai-agent-taobao-ordering) · [海外代采服务商](https://ecommerce-api.shanjing-inc.com/zh/use-cases/overseas-sourcing-agency)
- **开发者接入与支持**：[接入指南](https://ecommerce-api.shanjing-inc.com/zh/docs/guides/become-a-developer) · 微信 `dreamdesky` · 邮箱 `dream#shanjing-inc.com`（发邮件时将 `#` 替换为 `@`）
