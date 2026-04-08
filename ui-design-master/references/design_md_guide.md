# DESIGN.md 编写指南

## 一、DESIGN.md 是什么？

DESIGN.md 是 Google Stitch 提出的纯文本设计系统文档，AI Agent 可以读取它来生成一致的 UI。

**核心价值**：
- 不需要 Figma 导出
- 不需要 JSON Schema
- Markdown 是 LLM 最容易理解的格式
- 放入项目根目录，任何 AI 编码工具都能理解

---

## 二、DESIGN.md 的 9 个核心章节

### 章节1：Visual Theme & Atmosphere（视觉主题与氛围）

描述产品的整体设计哲学和视觉氛围。

```markdown
## 1. Visual Theme & Atmosphere

{产品名称}的网站是{设计哲学描述}。

**Key Characteristics:**
- {特点1}
- {特点2}
- {特点3}
```

**示例（Vercel）**：
```markdown
## 1. Visual Theme & Atmosphere

Vercel的网站是极简工程师风格——纯白背景、近黑文字、
极致负字间距。设计理念是"编译器对待代码"——每个
不必要的像素都被剥离。

**Key Characteristics:**
- Geist Sans with extreme negative letter-spacing (-2.4px to -2.88px)
- Shadow-as-border technique replaces traditional borders
- Pure white canvas with #171717 text
```

---

### 章节2：Color Palette & Roles（色彩系统与角色）

定义所有颜色及其功能角色。

```markdown
## 2. Color Palette & Roles

### Primary
- **Brand Color** (`#533afd`): 品牌主色，CTA 背景
- **Background** (`#ffffff`): 页面背景

### Text
- **Primary Text** (`#171717`): 主文字
- **Secondary Text** (`#666666`): 次文字

### Interactive
- **Link** (`#0071e3`): 链接颜色

### Status
- **Success** (`#10b981`): 成功状态
- **Error** (`#ef4444`): 错误状态

### Shadows
- **Border Shadow** (`rgba(0,0,0,0.08)`): 边框阴影
```

---

### 章节3：Typography Rules（排版规则）

定义字体、层级、字重、行高、字间距。

```markdown
## 3. Typography Rules

### Font Family
- **Primary**: Geist, Arial, sans-serif
- **Monospace**: Geist Mono, ui-monospace, monospace
- **OpenType Features**: "liga" enabled globally

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing |
|------|------|------|--------|-------------|----------------|
| Display | Geist | 48px | 600 | 1.0 | -2.4px |
| Heading | Geist | 32px | 600 | 1.25 | -1.28px |
| Body | Geist | 16px | 400 | 1.5 | normal |
| Caption | Geist | 14px | 400 | 1.33 | normal |
```

---

### 章节4：Component Stylings（组件样式）

定义按钮、卡片、输入框等组件的样式。

```markdown
## 4. Component Stylings

### Buttons
- **Primary**: 背景色 `#533afd`，文字白色，圆角 8px
- **Secondary**: 背景 `#f5f5f7`，文字 `#171717`，圆角 8px
- **Ghost**: 透明背景，边框 `#e5e5e5`

### Cards
- **Default**: 白色背景，圆角 12px，边框阴影
- **Elevated**: 悬停时阴影加深

### Inputs
- **Default**: 边框 `#e5e5e5`，圆角 8px
- **Focus**: 边框 `#0071e3`，阴影
- **Error**: 边框 `#ef4444`
```

---

### 章节5：Layout Principles（布局原则）

定义间距系统、网格、留白哲学。

```markdown
## 5. Layout Principles

### Spacing Scale
- 4px: 最小间距
- 8px: 紧凑间距
- 16px: 标准间距
- 24px: 卡片内边距
- 32px: 区块间距
- 48px: 章节间距

### Grid
- 12 列网格
- 24px 间距
- 最大宽度 1200px

### Whitespace Philosophy
- 大量留白，元素之间至少 24px
- 章节之间 48px+
```

---

### 章节6：Depth & Elevation（深度与层级）

定义阴影系统和表面层级。

```markdown
## 6. Depth & Elevation

### Shadow System
- **Level 0**: 无阴影，页面背景
- **Level 1**: 边框阴影 `0 0 0 1px rgba(0,0,0,0.08)`
- **Level 2**: 轻抬升 `0 2px 4px rgba(0,0,0,0.04)`
- **Level 3**: 多层阴影，弹窗

### Surface Hierarchy
- **Background**: `#ffffff`
- **Surface**: `#f5f5f7`
- **Elevated**: `#ffffff` + shadow
```

---

### 章节7：Do's and Don'ts（设计准则）

定义设计规范和反模式。

```markdown
## 7. Do's and Don'ts

### Do's
✓ 使用规定的字体和字号
✓ 保持足够的对比度
✓ 遵循间距系统
✓ 使用定义的色彩

### Don'ts
✗ 不要使用未定义的颜色
✗ 不要跳过间距层级
✗ 不要过度使用阴影
✗ 不要忽略移动端适配
```

---

### 章节8：Responsive Behavior（响应式行为）

定义断点、触摸目标、折叠策略。

```markdown
## 8. Responsive Behavior

### Breakpoints
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

### Touch Targets
- 最小触摸目标 44px × 44px
- 按钮间距至少 8px

### Collapsing Strategy
- 移动端：侧边栏折叠为汉堡菜单
- 表格：横向滚动或卡片列表
```

---

### 章节9：Agent Prompt Guide（Agent 提示指南）

提供快速参考和可直接使用的提示词。

```markdown
## 9. Agent Prompt Guide

### Quick Color Reference
- Primary: `#533afd`
- Background: `#ffffff`
- Text: `#171717`
- Border: `#e5e5e5`

### Ready-to-use Prompts

创建一个卡片：
"创建一个卡片组件，白色背景，圆角 12px，边框阴影，
内边距 24px，标题使用 24px/600，正文使用 16px/400"

创建一个按钮：
"创建一个主要按钮，背景 #533afd，白色文字，圆角 8px，
内边距 12px 24px，悬停时背景加深"
```

---

## 三、DESIGN.md 模板

```markdown
# Design System: {项目名称}

## 1. Visual Theme & Atmosphere
{视觉主题描述}

**Key Characteristics:**
- {特点列表}

## 2. Color Palette & Roles

### Primary
- **{颜色名}** (`#{十六进制}`): {用途}

### Text
- **Primary Text** (`#{十六进制}`): {用途}

### Interactive
- **{颜色名}** (`#{十六进制}`): {用途}

## 3. Typography Rules

### Font Family
- **Primary**: {字体名}
- **Monospace**: {字体名}

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing |
|------|------|------|--------|-------------|----------------|
| {角色} | {字体} | {大小} | {字重} | {行高} | {字间距} |

## 4. Component Stylings
{组件样式定义}

## 5. Layout Principles
{布局原则定义}

## 6. Depth & Elevation
{深度系统定义}

## 7. Do's and Don'ts
{设计准则}

## 8. Responsive Behavior
{响应式定义}

## 9. Agent Prompt Guide
{Agent 提示指南}
```

---

## 四、最佳实践

1. **保持简洁**：每个章节 100-300 字足够
2. **使用具体值**：不要说"大圆角"，说"圆角 12px"
3. **提供示例**：复杂概念用代码示例说明
4. **保持一致**：颜色值、字体名等保持统一命名
5. **迭代完善**：根据 AI 生成结果持续优化

---

## 五、检查清单

创建 DESIGN.md 时，确保：

- [ ] 包含全部 9 个章节
- [ ] 定义了完整的色彩系统
- [ ] 定义了完整的排版层级
- [ ] 提供了具体的数值（而非描述）
- [ ] 包含 Agent 提示指南
- [ ] 文件保存在项目根目录