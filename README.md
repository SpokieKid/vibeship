# VibeShip

> 让 Vibe Coders 零成本上线 AI 产品

## 一句话

用户付费，API 才跑。开发者零风险启动。

---

## 问题

Vibe coders 想做 AI 产品给别人用，但：
- 不想在没收入时预付 API 费用
- 不想处理支付集成
- 不想管理 API keys 和配额

## 解决方案

VibeShip = **AI 产品的 Shopify**

1. 开发者上传产品（prompt + 简单配置）
2. 平台托管、处理支付、调用 API
3. 用户按需付费使用
4. 开发者分成，零预付

---

## 核心特性

### 对开发者
- ⚡ 5 分钟上线 AI 产品
- 💰 零成本启动，有收入才有支出
- 🔑 不需要管理任何 API key
- 📊 实时收入和使用 dashboard

### 对用户
- 💳 按需付费，用多少付多少
- 🔒 平台托管，安全可靠
- 🌍 统一的支付体验

---

## 技术架构

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   用户端    │────▶│  VibeShip   │────▶│  LLM APIs   │
│  (付费使用)  │     │   Gateway   │     │ (OpenAI等)  │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                    ┌──────┴──────┐
                    │             │
              ┌─────▼─────┐ ┌─────▼─────┐
              │  计费系统  │ │ 开发者后台 │
              │ (Stripe)  │ │ Dashboard │
              └───────────┘ └───────────┘
```

### 核心组件

1. **API Gateway** - 代理 OpenAI/Claude/其他模型
2. **Metering Service** - 实时计量 token 使用
3. **Billing Service** - Stripe 集成，充值+扣费
4. **Developer Portal** - 创建产品、查看收入
5. **User Wallet** - 用户余额管理

---

## 商业模式

### 收入来源
- API 调用 markup 20%（用户付 $1.20，API 成本 $1.00）
- 或固定平台费 15%

### 单位经济 (假设 20% markup)
| 指标 | 数值 |
|------|------|
| 用户支付 | $1.00 |
| 平台抽成 | $0.167 |
| API 成本 | $0.833 |
| 毛利率 | 16.7% |

### 增长策略
1. 初期零抽成，获取开发者
2. 达到 PMF 后逐步加 markup
3. 增值服务（自定义域名、分析、团队协作）

---

## 竞品分析

| 竞品 | 定位 | 我们的差异 |
|------|------|-----------|
| OpenRouter | API 聚合 | 我们面向终端用户，不是开发者 |
| Replicate | 模型托管 | 我们是完整产品平台，不只是 API |
| Poe | AI 聊天平台 | 我们让开发者拥有自己的产品 |
| GPTs Store | OpenAI 生态 | 我们跨模型，更 indie-friendly |

---

## MVP 范围

### Phase 1 (2 周)
- [ ] Landing page + waitlist
- [ ] 基础 API gateway (OpenAI only)
- [ ] 简单计费 (预充值模式)
- [ ] 开发者创建产品 (prompt only)

### Phase 2 (4 周)
- [ ] 多模型支持 (Claude, Gemini)
- [ ] 用户钱包系统
- [ ] Stripe 集成
- [ ] 开发者 dashboard

### Phase 3 (8 周)
- [ ] 自定义 UI 模板
- [ ] 自定义域名
- [ ] 团队协作
- [ ] 分析和报告

---

## 冷启动策略

### 开发者获取
1. 在 Twitter/X 找 vibe coding 相关讨论
2. 发布到 Product Hunt
3. 写 "零成本做 AI 产品" 教程引流

### 解决信任问题
1. 开源 gateway 代码
2. 透明的定价和计费
3. 平台担保：用户付款 7 天内可退

### 解决冷启动资金
1. 平台预垫付 API 费用
2. 从用户付款中实时回收
3. 设置单次调用上限防止滥用

---

## 技术栈建议

- **Frontend**: Next.js + Tailwind
- **Backend**: Node.js / Bun
- **Database**: PostgreSQL + Redis
- **Payment**: Stripe
- **Infra**: Vercel / Railway

---

## 命名候选

- VibeShip ✅ (当前选择)
- ZeroLaunch
- PayPerAI
- ShipFree
- AIBootstrap

---

## 下一步

1. ✅ Landing page 验证需求
2. 收集 waitlist，找 10 个种子用户
3. 深度访谈，确认痛点
4. 开发 MVP

---

## 联系

项目发起：Arvin (@arvinatwild)
