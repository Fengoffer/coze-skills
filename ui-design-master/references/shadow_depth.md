# 阴影与深度系统

## 一、阴影系统类型

### 类型1：边框阴影（Vercel 风格）

**核心概念**：用 box-shadow 替代 border，实现更柔和的边界效果。

```css
/* 基础边框阴影 */
.shadow-border {
  box-shadow: 0px 0px 0px 1px rgba(0, 0, 0, 0.08);
}

/* 悬停状态 */
.shadow-border:hover {
  box-shadow: 0px 0px 0px 1px rgba(0, 0, 0, 0.12);
}
```

**优势**：
- 更柔和的视觉效果
- 圆角过渡更自然
- 可以叠加多层效果
- 不影响盒模型计算

### 类型2：蓝色调阴影（Stripe 风格）

**核心概念**：阴影带有蓝色调，与品牌色协调。

```css
/* Stripe 蓝色调阴影 */
.shadow-blue-tinted {
  box-shadow: 
    rgba(50, 50, 93, 0.25) 0px 2px 5px,
    rgba(0, 0, 0, 0.1) 0px 1px 3px;
}

/* 更深的蓝色阴影 */
.shadow-blue-deep {
  box-shadow: 
    rgba(3, 3, 39, 0.25) 0px 4px 10px,
    rgba(0, 0, 0, 0.15) 0px 2px 5px;
}
```

**优势**：
- 阴影与品牌色协调
- 金融科技专业感
- 比纯黑阴影更柔和

### 类型3：半透明边框（Linear 风格）

**核心概念**：暗色主题下使用半透明白色边框。

```css
/* Linear 暗色边框 */
.shadow-dark-border {
  border: 1px solid rgba(255, 255, 255, 0.05);
}

/* 标准暗色边框 */
.shadow-dark-standard {
  border: 1px solid rgba(255, 255, 255, 0.08);
}
```

**适用场景**：暗色主题、沉浸式界面

### 类型4：多层阴影叠加

**核心概念**：多个阴影层叠加，模拟真实光照。

```css
/* Vercel 卡片阴影（3层）*/
.shadow-card {
  box-shadow: 
    rgba(0, 0, 0, 0.08) 0px 0px 0px 1px,  /* 边框层 */
    rgba(0, 0, 0, 0.04) 0px 2px 2px,      /* 抬升层 */
    rgba(0, 0, 0, 0.04) 0px 8px 8px -8px; /* 环境层 */
}

/* 更高的卡片阴影 */
.shadow-card-elevated {
  box-shadow: 
    rgba(0, 0, 0, 0.08) 0px 0px 0px 1px,
    rgba(0, 0, 0, 0.04) 0px 4px 4px,
    rgba(0, 0, 0, 0.06) 0px 12px 24px -12px;
}
```

---

## 二、深度层级系统

### Vercel 深度系统

| 层级 | 阴影 | 用途 |
|------|------|------|
| 0 | 无阴影 | 页面背景 |
| 1 | 边框阴影 | 卡片、输入框 |
| 2 | 边框 + 抬升 | 悬停卡片 |
| 3 | 多层叠加 | 弹窗、下拉菜单 |

### Linear 深度系统（暗色）

| 层级 | 背景 | 边框 | 用途 |
|------|------|------|------|
| 0 | `#08090a` | 无 | 页面背景 |
| 1 | `#0f1011` | `rgba(255,255,255,0.05)` | 侧边栏、面板 |
| 2 | `#191a1b` | `rgba(255,255,255,0.08)` | 卡片、下拉 |
| 3 | `#28282c` | `rgba(255,255,255,0.08)` | 悬浮元素 |

### Stripe 深度系统

| 层级 | 阴影 | 用途 |
|------|------|------|
| 0 | 无阴影 | 页面背景 |
| 1 | 蓝色调阴影 | 卡片 |
| 2 | 深蓝阴影 | 悬停卡片 |
| 3 | 多层蓝阴影 | 弹窗、工具提示 |

---

## 三、阴影系统最佳实践

### 实践1：分层定义

```css
/* 定义阴影变量 */
--shadow-border: 0 0 0 1px rgba(0, 0, 0, 0.08);
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);

/* 组合使用 */
.card {
  box-shadow: var(--shadow-border), var(--shadow-sm);
}

.card:hover {
  box-shadow: var(--shadow-border), var(--shadow-md);
}
```

### 实践2：与圆角配合

```css
/* 小圆角 + 轻阴影 */
.button {
  border-radius: 6px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

/* 中圆角 + 中阴影 */
.card {
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

/* 大圆角 + 重阴影 */
.modal {
  border-radius: 16px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}
```

### 实践3：暗色主题阴影

```css
/* 暗色主题使用发光效果而非阴影 */
.dark-card {
  background: #191a1b;
  border: 1px solid rgba(255, 255, 255, 0.08);
  /* 可选：添加微妙的发光 */
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
}

/* 暗色悬停使用亮度提升 */
.dark-card:hover {
  border-color: rgba(255, 255, 255, 0.12);
  background: #28282c;
}
```

---

## 四、常见阴影模式

### 卡片阴影

```css
/* 轻量卡片 */
.card-light {
  box-shadow: 0 0 0 1px rgba(0, 0, 0, 0.08);
}

/* 标准卡片 */
.card-standard {
  box-shadow: 
    0 0 0 1px rgba(0, 0, 0, 0.08),
    0 2px 4px rgba(0, 0, 0, 0.04);
}

/* 强调卡片 */
.card-emphasis {
  box-shadow: 
    0 0 0 1px rgba(0, 0, 0, 0.08),
    0 4px 8px rgba(0, 0, 0, 0.08);
}
```

### 下拉菜单阴影

```css
.dropdown {
  box-shadow: 
    0 0 0 1px rgba(0, 0, 0, 0.08),
    0 8px 16px rgba(0, 0, 0, 0.12);
}
```

### 弹窗阴影

```css
.modal {
  box-shadow: 
    0 0 0 1px rgba(0, 0, 0, 0.1),
    0 20px 40px rgba(0, 0, 0, 0.2);
}
```

### 工具提示阴影

```css
.tooltip {
  box-shadow: 
    0 0 0 1px rgba(0, 0, 0, 0.08),
    0 4px 8px rgba(0, 0, 0, 0.1);
}
```

---

## 五、阴影系统检查清单

创建阴影系统时，确保：

- [ ] 定义了至少 4 个深度层级
- [ ] 选择了合适的阴影风格（边框/蓝色调/半透明）
- [ ] 阴影与圆角协调
- [ ] 暗色主题有对应的阴影策略
- [ ] 悬停状态有阴影变化
- [ ] 弹窗/下拉有足够深的阴影