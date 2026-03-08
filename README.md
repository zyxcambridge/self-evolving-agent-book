# 📚 《自进化智能体》书籍官网

> 动态记忆与持续运行的架构实践

[![Deploy to GitHub Pages](https://github.com/zyxcambridge/self-evolving-agent-book/actions/workflows/deploy.yml/badge.svg)](https://github.com/zyxcambridge/self-evolving-agent-book/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🌐 访问网站

**GitHub Pages:** https://zyxcambridge.github.io/self-evolving-agent-book/

**京东购买:** https://item.jd.com/10210690673015.html

---

## 📖 书籍信息

| 项目 | 内容 |
|------|------|
| **书名** | 自进化智能体 |
| **副标题** | 动态记忆与持续运行的架构实践 |
| **作者** | 张益新 & 谢婷婷 |
| **出版社** | 电子工业出版社 |
| **出版时间** | 2026 年 1 月 |
| **页数** | 272 页 |
| **ISBN** | 978-7-121-51835-5 |
| **定价** | ¥99.00 |

---

## 🎯 7 大核心系统

1. **感知系统** - 多模态信息输入
2. **工具系统** - 外部能力调用
3. **推理系统** - 逻辑分析与决策
4. **记忆系统** - 动态记忆管理
5. **反思系统** - 自我评估与优化
6. **动作系统** - 执行与反馈
7. **协同系统** - 多 Agent 协作

---

## 🚀 CI/CD 自动部署

本仓库使用 GitHub Actions 实现自动部署：

```yaml
# 推送代码到 main 分支
git push origin main

# GitHub Actions 自动触发
# → 构建 → 部署 → GitHub Pages 更新
```

### 部署流程

```mermaid
graph LR
    A[Push to main] --> B[GitHub Actions]
    B --> C[Build]
    C --> D[Upload Artifact]
    D --> E[Deploy to Pages]
    E --> F[Live Site]
```

### 手动触发部署

```bash
# 或者在 GitHub 页面
# Actions → Deploy to GitHub Pages → Run workflow
```

---

## 📁 项目结构

```
book-website/
├── .github/
│   └── workflows/
│       └── deploy.yml      # CI/CD 配置文件
├── index.html              # 主页面 (41KB)
├── package.json            # 项目配置
└── README.md               # 说明文档
```

---

## 🎨 网站功能

- ✅ 响应式设计（手机/平板/电脑）
- ✅ 书籍封面展示 + 光效动画
- ✅ 7 大系统可视化
- ✅ 推广视频专区
- ✅ 免费试读下载
- ✅ 常见问题 FAQ
- ✅ 作者简介
- ✅ 联系方式
- ✅ 读者评价
- ✅ 进度条统计
- ✅ CTA 购买区

---

## 🛠️ 本地开发

```bash
# 克隆仓库
git clone https://github.com/zyxcambridge/self-evolving-agent-book.git

# 进入目录
cd book-website

# 方式 1: 使用 Python
python3 -m http.server 8080

# 方式 2: 使用 Node.js (需要安装 live-server)
npm install -g live-server
npm run dev

# 访问 http://localhost:8080
```

---

## 📊 部署状态

| 环境 | 状态 | URL |
|------|------|-----|
| **Production** | ✅ Auto | https://zyxcambridge.github.io/self-evolving-agent-book/ |
| **Local** | ✅ Manual | http://localhost:8080 |

---

## 👥 作者

### 张益新
- Google GDE (Google Developer Expert)
- 8 年 AI 开发经验
- NeurIPS 2025 CURE-Bench 亚军

### 谢婷婷
- 商汤科技博士
- AI 研究员
- 专注智能体架构

---

## 📬 联系方式

- **邮箱**: self-evolving-agent@example.com
- **读者群**: 微信公众号搜索"自进化智能体"
- **GitHub**: https://github.com/zyxcambridge/self-evolving-agent-book

---

## 📄 许可证

MIT License © 2026 张益新 & 谢婷婷

---

## 🌟 Star History

如果这个项目对你有帮助，请给个 ⭐ Star！

---

**🚀 让 AI 从"被动应答"蜕变为"主动行动"的智能伙伴！**
