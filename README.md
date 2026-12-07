# 音标小课堂 · 小学英语发音练习

按音标分类的小学英语发音练习网页。题目基于小学阶段常见单词，支持两种题型、即时检查音标、按发音统计正确率，以及专项 / AI 专项练习。

## 功能

- **题型一 · 找不同**：给出三个单词，选出划线部分发音不同的一个。
- **题型二 · 找相同**：给出一个单词，从 A/B/C 中选出划线部分发音相同的一个。
- **即时检查**：每题「检查答案」后显示每个划线片段的音标与解析。
- **发音统计**：按音标统计累计正确率、最近一次正确率、易错次数，并提供「专项练习」「专项 AI 练习」入口。
- **专项练习**：从现有词库按指定发音生成 10 题。
- **专项 AI 练习**：调用 DeepSeek 生成新单词并按发音去重入库。

## 文件结构

```
index.html                  页面结构
styles.css                  作业本风格样式
wordbank.js                 按音标分类的本地词库（离线兜底）
app.js                      前端逻辑（答题 / 统计 / 专项 / 云服务接入）
cloudfunctions/phonicsAI/   DeepSeek 代理云函数（API 密钥仅在云函数环境变量中）
cloudbase/                  数据库表结构与词库种子
```

## 安全说明

DeepSeek API 密钥 **不在本仓库中**。它只作为 CloudBase 云函数 `phonicsAI` 的环境变量 `DEEPSEEK_API_KEY` 保存，前端通过 `callFunction` 间接调用，避免密钥泄露到浏览器。

## CloudBase 配置

- 环境 ID：`civil-prawn-d0gflguvzee35fad8`（区域 ap-shanghai）
- 数据库：PostgreSQL，表 `phonics_words`（词库）与 `phonics_attempts`（答题记录），已启用 RLS
- 匿名登录：已开启
- 云函数：`phonicsAI`，Handler `index.main`，超时 60s

## 部署

静态站点：把本目录作为根目录部署；首次访问会自动匿名登录并从 CloudBase 读取词库与学习记录。云服务不可用时自动回退到本地词库，练习仍可进行，但成绩不入库。
