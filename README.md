# 🍗 KFC疯狂星期四文案仓库

> 专为VS Code插件提供的高质量KFC疯狂星期四文案集合

## 📖 简介

这个仓库收集和整理了各种有趣的KFC疯狂星期四文案，供开发者在其VS Code插件中使用。所有文案都经过精心挑选和分类，确保内容质量。

## 🎯 特点

- ✨ **高质量文案** - 精选15条经典搞笑文案
- 🏷️ **分类管理** - 按主题分为5个类别
- 📊 **元数据丰富** - 包含作者、点赞数、标签等信息
- 🔄 **版本控制** - 支持版本管理和更新历史
- 🌍 **公开访问** - 完全开源，任何人都可以使用

## 📁 文件说明

- `quotes.json` - 主要的文案数据文件（JSON格式）

## 🎨 文案分类

| 分类 | 数量 | 描述 |
|------|------|------|
| 经典搞笑 | 3条 | 经典的KFC疯狂星期四搞笑文案 |
| 程序员专属 | 3条 | 程序员群体专属的技术梗文案 |
| 搞怪整活 | 3条 | 创意搞怪、脑洞大开的文案 |
| 温情浪漫 | 3条 | 温柔浪漫、充满爱意的文案 |
| 网络热点 | 3条 | 基于网络热点的流行文案 |

## 🚀 如何使用

### 在VS Code插件中使用

1. **获取Raw文件URL**
   ```
   https://raw.githubusercontent.com/YOUR_USERNAME/kfc-crazy-thursday-quotes/main/quotes.json
   ```

2. **在插件中引用**
   ```javascript
   const GITHUB_REPO_URL = 'https://raw.githubusercontent.com/YOUR_USERNAME/kfc-crazy-thursday-quotes/main/quotes.json';

   // 使用axios获取数据
   const response = await axios.get(GITHUB_REPO_URL);
   const quotesData = response.data;

   // 解析所有文案
   const quotes = [];
   for (const category in quotesData.categories) {
     for (const item of quotesData.categories[category]) {
       quotes.push(item.text);
     }
   }
   ```

### 数据结构

```json
{
  "version": "1.0.0",
  "lastUpdate": "2024-11-18T09:27:00.000Z",
  "description": "KFC疯狂星期四文案集合",
  "categories": {
    "分类名": [
      {
        "id": 1,
        "text": "文案内容",
        "author": "作者",
        "likes": 1234,
        "tags": ["标签1", "标签2"]
      }
    ]
  },
  "statistics": {
    "totalQuotes": 15,
    "totalLikes": 225317,
    "mostPopularCategory": "网络热点",
    "averageLikesPerQuote": 15021
  }
}
```

## 🤝 贡献指南

欢迎贡献更多优质文案！

### 添加文案

1. Fork本仓库
2. 在 `quotes.json` 的相应分类中添加新文案
3. 确保格式正确
4. 提交Pull Request

### 文案要求

- ✅ 内容积极向上
- ✅ 幽默有趣
- ✅ 字数适中（50-200字）
- ❌ 政治敏感内容
- ❌ 暴力低俗内容
- ❌ 广告宣传内容

### 添加格式

```json
{
  "id": 16,
  "text": "新的文案内容",
  "author": "作者名",
  "likes": 0
}
```

## 📈 统计信息

- 📝 **总文案数**: 15条
- ❤️ **总点赞数**: 225,317
- 🏆 **最受欢迎分类**: 网络热点
- ⭐ **平均点赞数**: 15,021

## 🔄 更新记录

### v1.0.1 (2024-11-19)
- 🔧 移除所有文案的tags属性
- 📦 简化数据结构
- 📚 更新文档说明

### v1.0.0 (2024-11-18)
- ✨ 初始版本发布
- 📝 添加15条精选文案
- 🏷️ 建立5个分类体系
- 📊 添加统计信息

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🔗 相关链接

- [VS Code插件开发指南](https://code.visualstudio.com/api)
- [JSON格式说明](https://www.json.org/)
- [Markdown语法](https://www.markdownguide.org/)

---

**🍗 享受文案创作的乐趣，让更多人感受KFC疯狂星期四的快乐！**

如果这个仓库对你有帮助，请给个⭐Star支持一下！