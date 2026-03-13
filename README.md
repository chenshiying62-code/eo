# Easy Offer - 智能简历生成与优化平台

## 📖 项目简介

Easy Offer 是一款"傻瓜式"但"专家级"的简历生成工具，用 AI 解决简历内容策略问题。用户只需提供碎片化信息，AI 自动完成内容润色、逻辑重构、排版设计，并支持多格式导出。

## ✨ 核心功能

### 1. 智能输入 (Smart Input)
- **多源导入**：支持上传旧简历（PDF/Word/图片）、LinkedIn 链接抓取
- **语音口述**：像发微信一样说经历，AI 自动转化为专业术语
- **手动填写**：从零开始创建简历

### 2. AI 内容引擎 (The Brain)
- **STAR 法则重写**：将平淡经历转化为亮点，如"负责销售" → "负责华东区销售，通过优化流程，Q3 销售额同比增长 25%"
- **JD 靶向优化**：识别目标职位关键词，自动调整简历内容，提升 ATS 通过率
- **语言风格选择**：专业稳重、现代极简、创意活泼三种风格

### 3. 排版控制 (Layout & Control)
- **智能缩放**：一页纸/两页纸模式，AI 自动调整内容
- **模板切换**：8 套经过 HR 验证的模板（经典黑白、现代极简、创意多彩等）
- **PPT 模式**：一键生成 16:9 的 PPT 简历/作品集

### 4. 版本管理
- 针对不同公司保存不同版本（如：阿里版、字节版）
- 快速复制、编辑、导出各个版本

### 5. 隐私模式
- 脱敏导出功能，一键隐藏姓名、电话、邮箱
- 安全分享简历给猎头或在公开平台展示

### 6. AI 面试官
- 根据简历自动生成 5 个面试官最可能问的问题
- 提供参考回答和答题思路

### 7. 多格式导出
- **PDF**：矢量高清，打印不失真
- **Word**：可二次编辑，格式保持完整
- **PPT**：16:9 比例，适合汇报型求职

### 8. ATS 检测报告
- 导出前给简历打分
- 提示"缺少关键词"、"格式机器无法读取"等风险

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

打开浏览器访问 [http://localhost:3000](http://localhost:3000)

### 构建生产版本

```bash
npm run build
npm start
```

## 📁 项目结构

```
easy-offer/
├── app/
│   ├── layout.tsx          # 根布局
│   ├── page.tsx            # 首页
│   └── globals.css         # 全局样式
├── components/
│   ├── SmartInput.tsx      # 智能输入组件
│   ├── ResumeEditor.tsx    # 简历编辑器
│   ├── ResumePreview.tsx   # 简历预览
│   ├── InterviewPrep.tsx   # AI 面试官
│   └── VersionManager.tsx  # 版本管理
├── lib/
│   ├── ai-engine.ts        # AI 内容引擎
│   ├── resume-templates.ts # 简历模板
│   └── export-utils.ts     # 导出工具
└── public/                 # 静态资源
```

## 🛠️ 技术栈

- **前端框架**：Next.js 14 + React 18
- **样式**：Tailwind CSS
- **动画**：Framer Motion
- **图标**：Lucide React
- **PDF 导出**：jsPDF + html2canvas
- **Word 导出**：docx
- **类型检查**：TypeScript

## 📋 使用说明

### 创建简历

1. 点击"开始创建简历"
2. 选择输入方式：
   - 上传旧简历（PDF/Word/图片）
   - 输入 LinkedIn 链接
   - 语音口述
   - 手动填写
3. 粘贴目标职位描述（可选）
4. 点击"开始 AI 优化"
5. 选择模板和页数
6. 预览并导出

### AI 面试准备

1. 点击导航栏"AI 面试官"
2. 选择一份简历
3. AI 自动生成面试题和参考答案
4. 展开查看详细答案要点

### 版本管理

1. 点击导航栏"版本管理"
2. 查看所有已保存的版本
3. 可以编辑、复制、导出、删除版本
4. 点击"新建版本"创建针对不同公司的简历

### 隐私模式

1. 在简历编辑器右上角切换"隐私模式"
2. 个人信息将自动脱敏（XXX）
3. 适合分享给猎头或在公开平台展示

## 🎯 产品差异化

与市面上的简历工具相比，Easy Offer 的核心优势：

| 功能 | Canva | Grammarly | Easy Offer |
|------|-------|-----------|------------|
| 排版 | ✅ | ❌ | ✅ |
| 纠错 | ❌ | ✅ | ✅ |
| AI 内容优化 | ❌ | ❌ | ✅ |
| JD 靶向优化 | ❌ | ❌ | ✅ |
| 面试准备 | ❌ | ❌ | ✅ |
| 版本管理 | ❌ | ❌ | ✅ |
| 隐私保护 | ❌ | ❌ | ✅ |

## 💡 AI 内容引擎说明

当前版本使用简化的模拟逻辑展示功能。实际生产环境中，建议集成以下 AI 服务：

- **OpenAI GPT-4**：强大的文本生成和理解能力
- **Anthropic Claude 3.5 Sonnet**：在长文本写作和逻辑上表现更好
- **Tencent Hunyuan**：中文处理能力强，适合中文简历

集成示例：

```typescript
// ai-engine.ts 中替换简化逻辑
import OpenAI from 'openai'

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY
})

export async function applySTARRule(description: string) {
  const response = await openai.chat.completions.create({
    model: 'gpt-4',
    messages: [
      {
        role: 'system',
        content: '你是一位专业的简历优化专家，擅长使用 STAR 法则重写简历内容。'
      },
      {
        role: 'user',
        content: `请用 STAR 法则重写以下工作经历，使其更加专业和有说服力：\n${description}`
      }
    ]
  })

  return response.choices[0].message.content
}
```

## 📝 待办事项

- [ ] 集成真实 AI 模型（GPT-4 / Claude）
- [ ] 实现文件上传后的真实解析（PDF/Word/图片）
- [ ] 实现 LinkedIn 链接抓取
- [ ] 集成语音识别（Web Speech API）
- [ ] 实现用户登录和数据持久化
- [ ] 添加更多模板（目标 20+）
- [ ] 优化 Word 导出格式
- [ ] 添加协作功能
- [ ] 实现简历对比功能

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**让才华被看见，Offer 轻松拿！**
