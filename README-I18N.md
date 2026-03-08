# 🌍 Multi-Language Support | 多语言支持

## 📋 Architecture | 架构

```
book-website/
├── index.html              # 中文版 (Chinese)
├── index-en.html           # 英文版 (English)
├── index-redirect.html     # 智能重定向页 (Smart redirect)
└── README-I18N.md          # 本文档
```

## 🌐 Access URLs | 访问地址

### Main Site | 主站
```
https://zyxcambridge.github.io/self-evolving-agent-book/
```

### Chinese Version | 中文版
```
https://zyxcambridge.github.io/self-evolving-agent-book/index.html
```

### English Version | 英文版
```
https://zyxcambridge.github.io/self-evolving-agent-book/index-en.html
```

## 🎯 Auto-Detection Logic | 自动检测逻辑

### Detection Methods | 检测方法

1. **Browser Language | 浏览器语言**
   ```javascript
   navigator.language // e.g., "zh-CN", "en-US"
   ```

2. **Timezone | 时区**
   ```javascript
   Intl.DateTimeFormat().resolvedOptions().timeZone
   // e.g., "Asia/Shanghai", "Europe/London"
   ```

3. **User Preference | 用户偏好**
   ```javascript
   localStorage.getItem('preferred_language')
   ```

### Redirect Rules | 重定向规则

| Condition | Redirect To |
|-----------|-------------|
| Browser language contains "zh" | `index.html` (中文) |
| Timezone is Asia/Shanghai | `index.html` (中文) |
| Browser language is "en" | `index-en.html` (English) |
| Timezone is Europe/London | `index-en.html` (English) |
| Other | Default to English |

## 🔄 Manual Switch | 手动切换

Both versions have a language switcher button:

- **Chinese version**: Top-right "🇬🇧 English" button
- **English version**: Top-right "🇨🇳 中文" button

## 📊 Geo-Location Strategy | 地理位置策略

### China (中国大陆)
- **Language**: Chinese (简体中文)
- **Content**: 京东购买链接
- **Features**: 微信/QQ 分享

### UK/Europe (英国/欧洲)
- **Language**: English
- **Content**: Amazon/International links
- **Features**: Twitter/LinkedIn sharing

### US (美国)
- **Language**: English
- **Content**: Amazon.com links
- **Features**: Twitter/Facebook sharing

## 🚀 Deployment | 部署

### GitHub Pages Setup

1. Both `index.html` and `index-en.html` are in the `main` branch
2. GitHub Pages serves from `main` branch automatically
3. No additional configuration needed

### Default Page

By default, GitHub Pages serves `index.html` (Chinese version).

To use smart redirect as default:
```bash
# Rename files
mv index.html index-zh.html
mv index-redirect.html index.html
```

## 💡 Best Practices | 最佳实践

### 1. Content Sync | 内容同步
When updating content, update both versions:
```bash
# Edit Chinese version
vim index.html

# Edit English version  
vim index-en.html

# Commit both
git add index.html index-en.html
git commit -m "Update both language versions"
git push
```

### 2. Language Preference Storage
User's manual choice is saved in localStorage:
```javascript
localStorage.setItem('preferred_language', 'en');
```

### 3. Gentle Prompt Option
Instead of auto-redirect, can show a prompt:
```javascript
if (shouldSuggestSwitch()) {
    showLanguageSwitchPrompt();
}
```

## 📈 Analytics | 数据分析

Track language usage:
```javascript
// Add to both versions
const lang = window.location.href.includes('index-en') ? 'en' : 'zh';
analytics.track('page_view', { language: lang });
```

## 🎨 Design Consistency | 设计一致性

Both versions share:
- ✅ Same color scheme (#4db6ac teal gradient)
- ✅ Same animations (floating, pulsing)
- ✅ Same responsive breakpoints
- ✅ Same section structure

## 📝 Translation Notes | 翻译说明

### Key Terms | 关键术语

| Chinese | English |
|---------|---------|
| 自进化智能体 | Self-Evolving Agents |
| 动态记忆 | Dynamic Memory |
| 持续运行 | Continuous Operation |
| 7 大系统 | 7 Core Systems |
| 感知系统 | Perception System |
| 记忆系统 | Memory System |
| 反思系统 | Reflection System |

### Cultural Adaptation | 文化适配

**Chinese Version:**
- References: 傅盛 AI 龙虾
- Platforms: 微信，QQ, 微博
- E-commerce: 京东

**English Version:**
- References: Generic AI concepts
- Platforms: Twitter, LinkedIn
- E-commerce: Amazon (future)

## 🔧 Future Enhancements | 未来优化

- [ ] Add more languages (Japanese, Korean)
- [ ] i18n framework integration
- [ ] Automated translation workflow
- [ ] Region-specific content (pricing, links)
- [ ] A/B testing for different regions

---

**🌍 Built with global audience in mind | 为全球用户打造**
