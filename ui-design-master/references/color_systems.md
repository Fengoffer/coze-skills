# 色彩系统详解

## 一、色彩角色命名规范

### 基础角色

```css
/* 主色系统 */
--color-primary: #533afd;           /* 品牌主色 */
--color-primary-hover: #4434d4;     /* 主色悬停 */
--color-primary-light: #b9b9f9;     /* 主色淡化 */

/* 背景系统 */
--color-background: #ffffff;        /* 页面背景 */
--color-surface: #f5f5f7;           /* 表面/卡片背景 */
--color-surface-elevated: #ffffff;  /* 抬升表面 */

/* 文字系统 */
--color-text-primary: #171717;      /* 主文字 */
--color-text-secondary: #666666;    /* 次文字 */
--color-text-tertiary: #8a8f98;     /* 三级文字 */
--color-text-muted: #b0b0b0;        /* 静音文字 */

/* 交互系统 */
--color-interactive: #0071e3;       /* 链接、按钮 */
--color-interactive-hover: #0077ed; /* 交互悬停 */

/* 状态系统 */
--color-success: #10b981;           /* 成功 */
--color-warning: #f59e0b;           /* 警告 */
--color-error: #ef4444;             /* 错误 */

/* 边框系统 */
--color-border: #e5e5e5;            /* 边框 */
--color-border-subtle: #f0f0f0;     /* 淡边框 */

/* 阴影系统 */
--color-shadow: rgba(0,0,0,0.08);   /* 阴影色 */
```

### 暗色主题角色

```css
/* 暗色背景系统 */
--color-background-dark: #08090a;       /* 最深背景 */
--color-surface-dark-1: #0f1011;        /* 面板背景 */
--color-surface-dark-2: #191a1b;        /* 抬升表面 */
--color-surface-dark-3: #28282c;        /* 最高表面 */

/* 暗色文字系统 */
--color-text-dark-primary: #f7f8f8;     /* 主文字 */
--color-text-dark-secondary: #d0d6e0;   /* 次文字 */
--color-text-dark-tertiary: #8a8f98;    /* 三级文字 */

/* 暗色边框系统 */
--color-border-dark: rgba(255,255,255,0.08);  /* 标准边框 */
--color-border-dark-subtle: rgba(255,255,255,0.05); /* 淡边框 */
```

---

## 二、顶级公司色彩系统

### Vercel 色彩系统

```css
/* 基础色 */
--vercel-black: #171717;
--vercel-white: #ffffff;

/* 工作流三色 */
--vercel-ship: #ff5b4f;      /* Ship Red */
--vercel-preview: #de1d8d;   /* Preview Pink */
--vercel-develop: #0a72ef;   /* Develop Blue */

/* 灰度 */
--gray-900: #171717;
--gray-600: #4d4d4d;
--gray-500: #666666;
--gray-400: #808080;
--gray-100: #ebebeb;
--gray-50: #fafafa;

/* 阴影 */
--shadow-border: rgba(0,0,0,0.08);
```

### Linear 色彩系统

```css
/* 暗色背景层级 */
--linear-marketing: #010102;
--linear-marketing-alt: #08090a;
--linear-panel: #0f1011;
--linear-surface-3: #191a1b;
--linear-surface-secondary: #28282c;

/* 文字层级 */
--linear-text-primary: #f7f8f8;
--linear-text-secondary: #d0d6e0;
--linear-text-tertiary: #8a8f98;
--linear-text-quaternary: #62666d;

/* 品牌色 */
--linear-brand: #5e6ad2;
--linear-accent: #7170ff;
--linear-accent-hover: #828fff;

/* 边框 */
--linear-border: rgba(255,255,255,0.05);
--linear-border-standard: rgba(255,255,255,0.08);
```

### Stripe 色彩系统

```css
/* 基础色 */
--stripe-purple: #533afd;
--stripe-navy: #061b31;
--stripe-white: #ffffff;

/* 强调色 */
--stripe-ruby: #ea2261;
--stripe-magenta: #f96bee;

/* 紫色系 */
--stripe-purple-hover: #4434d4;
--stripe-purple-deep: #2e2b8c;
--stripe-purple-light: #b9b9f9;

/* 阴影 */
--stripe-shadow-blue: rgba(50,50,93,0.25);
--stripe-shadow-black: rgba(0,0,0,0.1);
```

### Apple 色彩系统

```css
/* 基础色 */
--apple-black: #000000;
--apple-gray: #f5f5f7;
--apple-near-black: #1d1d1f;

/* 唯一强调色 */
--apple-blue: #0071e3;
--apple-link-blue: #0066cc;
--apple-bright-blue: #2997ff;

/* 暗色表面层级 */
--apple-dark-surface-1: #272729;
--apple-dark-surface-2: #262628;
--apple-dark-surface-3: #28282a;

/* 阴影 */
--apple-card-shadow: rgba(0,0,0,0.22);
```

---

## 三、色彩使用原则

### 原则1：品牌色克制

大多数顶级设计系统只使用 **1-2 个强调色**：

| 公司 | 强调色数量 | 颜色 |
|------|------------|------|
| Apple | 1 | 蓝色 |
| Linear | 1 | 紫色 |
| Stripe | 1 | 紫色 |
| Vercel | 3 | 红/粉/蓝（工作流） |

### 原则2：层级通过透明度管理

不要创建多个相近颜色，使用透明度变化：

```css
/* ✗ 不推荐：创建多个相近色 */
--color-primary-1: #533afd;
--color-primary-2: #665efd;
--color-primary-3: #7a7ffd;

/* ✓ 推荐：使用透明度 */
--color-primary: #533afd;
--color-primary-bg: rgba(83, 58, 253, 0.1);  /* 10% 透明度 */
--color-primary-border: rgba(83, 58, 253, 0.3); /* 30% 透明度 */
```

### 原则3：状态色标准化

```css
/* 成功 */
--color-success: #10b981;
--color-success-bg: rgba(16, 185, 129, 0.1);

/* 警告 */
--color-warning: #f59e0b;
--color-warning-bg: rgba(245, 158, 11, 0.1);

/* 错误 */
--color-error: #ef4444;
--color-error-bg: rgba(239, 68, 68, 0.1);
```

### 原则4：暗色主题反转逻辑

暗色主题不是简单反转，而是建立新层级：

```
亮色主题：白底 → 灰色表面 → 白色卡片
暗色主题：黑底 → 深灰表面 → 更浅灰卡片
```

---

## 四、色彩对比度要求

### WCAG 标准对比度

| 级别 | 正文文字 | 大标题 |
|------|----------|--------|
| AA | 4.5:1 | 3:1 |
| AAA | 7:1 | 4.5:1 |

### 常用组合对比度

| 组合 | 对比度 | 合规 |
|------|--------|------|
| `#171717` on `#ffffff` | 15.2:1 | AAA |
| `#ffffff` on `#08090a` | 17.5:1 | AAA |
| `#666666` on `#ffffff` | 5.7:1 | AA |
| `#0071e3` on `#ffffff` | 4.6:1 | AA |

---

## 五、色彩系统检查清单

创建色彩系统时，确保：

- [ ] 定义了所有基础角色（主色、背景、文字、交互、状态、边框、阴影）
- [ ] 定义了暗色主题变体（如果需要）
- [ ] 所有文字对比度符合 WCAG AA 标准
- [ ] 品牌色控制在 1-2 个
- [ ] 使用透明度管理层级而非创建相近色
- [ ] 定义了状态色（成功/警告/错误）