# 排版系统详解

## 一、排版层级系统

### 标准层级定义

| 层级 | 用途 | 字号范围 | 行高 | 字间距 |
|------|------|----------|------|--------|
| **Display** | 英雄标题、首屏大标题 | 48-72px | 1.0-1.2 | 负值 |
| **Heading** | 章节标题、卡片标题 | 24-40px | 1.1-1.3 | 负值 |
| **Body** | 正文、描述 | 14-18px | 1.5-1.8 | 正常 |
| **Caption** | 说明、标签 | 12-14px | 1.3-1.5 | 正常 |
| **Micro** | 极小标签、脚注 | 10-12px | 1.2-1.4 | 正常 |

### Vercel 排版系统

```
Display Hero:    48px / 600 / 1.0-1.17 / -2.4px 到 -2.88px
Section Heading: 40px / 600 / 1.2 / -2.4px
Sub-heading:     32px / 400-600 / 1.25-1.5 / -1.28px
Card Title:      24px / 500-600 / 1.33 / -0.96px
Body Large:      20px / 400 / 1.8 / normal
Body:            16-18px / 400-500 / 1.5-1.56 / normal
Caption:         12-14px / 400-500 / 1.33 / normal
```

### Linear 排版系统

```
Display XL:   72px / 510 / 1.0 / -1.584px
Display L:    64px / 510 / 1.0 / -1.408px
Display:      48px / 510 / 1.0 / -1.056px
Heading 1:    32px / 400 / 1.13 / -0.704px
Heading 2:    24px / 400 / 1.33 / -0.288px
Heading 3:    20px / 590 / 1.33 / -0.24px
Body Large:   18px / 400 / 1.6 / -0.165px
Body:         16px / 400-590 / 1.5 / normal
Small:        15px / 300-590 / 1.47-1.6 / -0.165px
Caption:      13-14px / 400-590 / 1.5 / -0.13px~-0.182px
```

### Stripe 排版系统

```
Display Hero:    56px / 300 / 1.03 / -1.4px
Display Large:   48px / 300 / 1.15 / -0.96px
Section Heading: 32px / 300 / 1.1 / -0.64px
Sub-heading:     26px / 300 / 1.12 / -0.26px
Card Title:      20px / 600 / 1.2 / normal
Body:            16-18px / 400 / 1.5-1.56 / normal
Caption:         14px / 500 / 1.43 / normal
```

### Apple 排版系统

```
Display Hero:   56px / 600 / 1.07 / -0.28px
Section:        40px / 600 / 1.1 / normal
Tile Heading:   28px / 400 / 1.14 / 0.196px
Card Title:     21px / 400-700 / 1.19 / 0.231px
Body:           17px / 400 / 1.47 / -0.374px
Button:         17px / 300-400 / 1.0-2.41 / normal
Link:           14px / 400 / 1.43 / -0.224px
Caption:        12-14px / 400-600 / 1.29-1.33 / -0.12px~-0.224px
```

---

## 二、字体选择指南

### 无衬线字体

| 字体 | 风格 | 适用场景 | 推荐搭配 |
|------|------|----------|----------|
| **Inter** | 现代、中性、全面 | 通用，任何场景 | JetBrains Mono |
| **Inter Variable** | 510字重特色 | Linear风格，暗色平台 | Berkeley Mono |
| **Geist** | 极致负字间距 | Vercel风格，工程师产品 | Geist Mono |
| **SF Pro** | 光学适配 | Apple风格，消费产品 | SF Mono |
| **sohne-var** | 300字重标题 | Stripe风格，金融产品 | SourceCodePro |

### 等宽字体

| 字体 | 特点 | 适用场景 |
|------|------|----------|
| **Geist Mono** | Vercel配套，现代 | 代码块、技术标签 |
| **JetBrains Mono** | 清晰易读 | 开发工具、IDE |
| **Berkeley Mono** | Linear配套 | 技术界面、终端 |
| **SourceCodePro** | Stripe配套 | 金融技术、代码展示 |
| **SF Mono** | Apple配套 | Apple风格产品 |

### 字体回退链

```css
/* 通用无衬线 */
font-family: Inter, SF Pro Display, -apple-system, system-ui, 
             Segoe UI, Roboto, sans-serif;

/* Vercel风格 */
font-family: Geist, Arial, Apple Color Emoji, sans-serif;

/* Apple风格 */
font-family: SF Pro Display, SF Pro Icons, Helvetica Neue, 
             Helvetica, Arial, sans-serif;

/* 等宽字体 */
font-family: 'JetBrains Mono', ui-monospace, SF Mono, 
             Menlo, Monaco, monospace;
```

---

## 三、字重使用策略

### 标准字重映射

| 字重值 | 名称 | 使用场景 |
|--------|------|----------|
| 300 | Light | Stripe标题风格、轻量设计 |
| 400 | Regular | 正文阅读、一般内容 |
| 500 | Medium | UI元素、导航、按钮 |
| 510 | Medium+ | Linear特色字重 |
| 600 | Semibold | 标题、强调 |
| 700 | Bold | 强调、极少使用 |

### 字重层级原则

**原则1：3个字重足够**

大多数设计系统只需要 3 个字重：
- 400（正文）
- 500（UI）
- 600（标题）

**原则2：避免连续字重**

```css
/* ✗ 不推荐：连续字重 */
font-weight: 400; /* 正文 */
font-weight: 500; /* 次标题 */
font-weight: 600; /* 标题 */

/* ✓ 推荐：有区分度的字重 */
font-weight: 400; /* 正文 */
font-weight: 500; /* UI元素 */
font-weight: 600; /* 强调标题 */
```

**原则3：大标题用轻字重**

Stripe 风格的反常规用法：
```css
.display-hero {
  font-size: 56px;
  font-weight: 300; /* 轻量，而非粗体 */
  letter-spacing: -1.4px;
}
```

---

## 四、行高策略

### 行高与字号关系

| 字号范围 | 行高范围 | 特点 |
|----------|----------|------|
| 48px+ | 1.0-1.2 | 极紧凑，压缩感 |
| 24-40px | 1.1-1.3 | 紧凑，标题感 |
| 16-20px | 1.5-1.8 | 舒适，阅读友好 |
| 12-14px | 1.3-1.5 | 适中，标签文字 |

### 行高计算规则

```css
/* 大标题：紧凑行高 */
.display {
  font-size: 48px;
  line-height: 1.0; /* 或 1.0-1.2 */
}

/* 正文：舒适行高 */
.body {
  font-size: 16px;
  line-height: 1.5; /* 或 1.5-1.8 */
}

/* 小文字：适中场高 */
.caption {
  font-size: 14px;
  line-height: 1.4; /* 或 1.3-1.5 */
}
```

---

## 五、字间距策略

### 负字间距的使用

**大标题必须用负字间距**：

| 字号 | Vercel | Linear | Stripe |
|------|--------|--------|--------|
| 72px | - | -1.584px | - |
| 64px | - | -1.408px | - |
| 56px | - | - | -1.4px |
| 48px | -2.4px | -1.056px | -0.96px |
| 40px | -2.4px | - | - |
| 32px | -1.28px | -0.704px | -0.64px |
| 24px | -0.96px | -0.288px | normal |
| 16px | -0.32px | normal | normal |

### 字间距计算经验

```
字间距 ≈ 字号 × (-0.02 到 -0.06)
```

例如：
- 48px × (-0.03) = -1.44px
- 32px × (-0.03) = -0.96px

---

## 六、OpenType 特性

### 常用特性

| 特性 | 说明 | 使用场景 |
|------|------|----------|
| `"liga"` | 连字 | 所有文字，提升美观 |
| `"tnum"` | 表格数字 | 数据表格、价格 |
| `"ss01"` | 风格集1 | Stripe风格自定义字形 |
| `"cv01"` | 字符变体 | Linear风格替换字形 |
| `"ss03"` | 风格集3 | Linear风格几何优化 |

### CSS 写法

```css
/* 启用连字（通用）*/
font-feature-settings: "liga";

/* Stripe 风格 */
font-feature-settings: "ss01";

/* Linear 风格 */
font-feature-settings: "cv01", "ss03";

/* 表格数字 */
font-feature-settings: "tnum";
```

---

## 七、排版系统检查清单

创建排版系统时，确保：

- [ ] 定义了完整的层级系统（Display → Micro）
- [ ] 选择了合适的主字体和等宽字体
- [ ] 设置了字体回退链
- [ ] 字重控制在 3-4 个
- [ ] 大标题使用了负字间距
- [ ] 正文行高在 1.5-1.8 范围
- [ ] 启用了合适的 OpenType 特性