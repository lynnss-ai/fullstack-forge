---
name: fe-miniprogram
description: 开发微信 / 抖音 / 支付宝小程序，包括原生小程序和 Taro / uni-app 跨端方案。当用户需要做小程序、用微信小程序 API、做跨平台小程序时使用。触发词：小程序、微信小程序、抖音小程序、支付宝小程序、Taro、uni-app、wxml、wxss。
---

# fullstack-forge:fe-miniprogram — 前端小程序

开发微信、抖音、支付宝小程序。

## 平台选择决策

| 场景 | 推荐方案 |
|---|---|
| 只发微信，追求性能和原生 API 完整性 | 微信原生（WXML/WXSS/JS） |
| 一套代码多端发布 | Taro 4（React 写法） / uni-app（Vue 写法） |
| 已有 React 团队 | Taro |
| 已有 Vue 团队 | uni-app |

**必须先与用户确认目标平台和技术方案**。

## 工作流程

1. **确认目标平台**：微信 / 抖音 / 支付宝 / 多端
2. **确认技术方案**：原生 / Taro / uni-app
3. **检查 AppID**：开发模式可用测试号
4. **实现页面 / 组件**
5. **真机预览**：用对应开发者工具

## 详细参考

- `references/wechat.md` — 微信小程序 API、组件、登录、支付
- `references/douyin.md` — 抖音小程序差异点
- `references/alipay.md` — 支付宝小程序差异点
- `references/cross-platform-taro.md` — Taro / uni-app 跨端注意事项

## 三平台核心差异

| 维度 | 微信 | 抖音 | 支付宝 |
|---|---|---|---|
| 文件后缀 | wxml/wxss | ttml/ttss | axml/acss |
| 全局对象 | wx | tt | my |
| 登录 | wx.login + code2session | tt.login | my.getAuthCode |
| 支付 | wx.requestPayment | tt.pay | my.tradePay |

## DECISION POINT

- 引入第三方组件库前必须问
- 涉及支付、登录、订阅消息等关键流程必须确认

## 引用资源

- `shared/conventions/naming.md`
