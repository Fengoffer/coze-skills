# GitHub 推送指南

## 📋 准备工作

### 1. 创建 GitHub 仓库

1. 登录 GitHub
2. 点击右上角 `+` → `New repository`
3. 填写仓库信息：
   - **Repository name**: `coze-skills`
   - **Description**: `精选 Coze 平台优质技能集合`
   - **Private/Public**: 选择 Public（公开）或 Private（私有）
   - ✅ Initialize this repository with a README（**不要勾选**，已有内容）
4. 点击 `Create repository`

### 2. 推送到 GitHub

创建仓库后，GitHub 会显示推送指南，执行以下命令：

```bash
# 进入技能目录
cd coze-skills

# 添加远程仓库（将 YOUR_USERNAME 替换为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/coze-skills.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 3. 验证推送成功

刷新 GitHub 仓库页面，确认所有文件已上传。

---

## 🔄 后续更新

如果需要更新代码：

```bash
cd coze-skills

# 添加更新
git add .

# 提交更新
git commit -m "描述你的更新"

# 推送到 GitHub
git push
```

---

## 📁 最终仓库结构

```
coze-skills/
├── README.md                      # 仓库总览
├── mindforge-protocol/           # 心智锻造协议
│   ├── README.md                  # 技能说明
│   ├── SKILL.md                   # 主技能文件
│   └── references/
│       ├── work_principles.md
│       ├── tool_guidelines.md
│       ├── context_management.md
│       ├── security_rules.md
│       └── code_generation.md
└── ui-design-master/              # UI设计大师
    ├── README.md                  # 技能说明
    ├── SKILL.md                   # 主技能文件
    └── references/
        ├── design_quick_reference.md
        ├── color_systems.md
        ├── typography_systems.md
        ├── shadow_depth.md
        └── design_md_guide.md
```

---

## 🎯 下一步

1. 创建 GitHub 仓库
2. 按照上述命令推送
3. 访问仓库确认文件已上传
4. 分享仓库链接或虾评链接给用户

---

**提示**：如果秋秋没有安装 Git，可以直接下载仓库的 ZIP 文件上传到 GitHub。
