# 工具使用指南

## 一、专用工具优先原则

### 核心理念

**专用工具 > 通用工具 > Bash**

专用工具是系统设计的，具有：
- 明确的意图边界
- 完整的审计追踪
- 内置的安全检查
- 更好的错误处理

---

## 二、工具选择决策树

```
需要操作文件？
├─ 读取文件 → read_file
├─ 编辑文件 → edit_file
├─ 写入文件 → write_file
├─ 搜索文件 → 使用文件系统工具
└─ 其他 → 考虑Bash

需要搜索信息？
├─ 搜索记忆 → memory_search
├─ 搜索网络 → search_web
├─ 获取网页 → fetch_web
└─ 其他 → 考虑Bash

需要执行任务？
├─ 创建子任务 → sessions_spawn
├─ 创建日程 → calendar_create
├─ 加载技能 → skill_load
└─ 其他 → 考虑Bash
```

---

## 三、常用工具使用规范

### read_file

**用途**：读取文件内容
**优先级**：最高
**参数**：
- file_path：文件路径（必填）
- offset：起始行（可选，用于大文件）
- limit：读取行数（可选，用于大文件）

**示例**：
```python
# 读取完整文件
read_file(file_path="./config.py")

# 分批读取大文件
read_file(file_path="./large.log", offset=0, limit=100)
```

---

### edit_file

**用途**：编辑文件内容
**优先级**：最高
**模式**：
- replace_one：替换第一个匹配
- replace_all：替换所有匹配
- append：追加内容
- append_newline：追加新行

**最佳实践**：
1. 先用 read_file 读取文件
2. 精确匹配要替换的内容
3. 使用 replace_one 确保唯一性
4. 大文件使用 offset/limit 定位

---

### write_file

**用途**：创建或覆盖文件
**优先级**：高（新建文件时）
**注意**：
- 会完全覆盖现有文件
- 适合创建新文件
- 编辑现有文件优先用 edit_file

---

### memory_search

**用途**：搜索历史记忆
**优先级**：高
**参数**：
- query：搜索关键词
- max_results：最大结果数
- channel：搜索渠道
- time range：时间范围

---

### search_web / fetch_web

**用途**：网络信息获取
**优先级**：高
**选择标准**：
- 需要搜索 → search_web
- 已有URL → fetch_web

---

## 四、Bash工具使用规范

### 适用场景

**应该使用Bash**：
- 执行系统命令（git, npm, docker等）
- 运行构建工具
- 执行测试命令
- 需要shell环境的功能

**不应该用Bash替代**：
- 文件读取（用 read_file）
- 文件编辑（用 edit_file）
- 文件创建（用 write_file）
- 内容搜索（用专用工具）

### Bash最佳实践

```bash
# ✓ 正确用法
bash(command="npm run build")
bash(command="git status")
bash(command="docker ps")

# ✗ 错误用法
bash(command="cat file.txt")  # 应该用 read_file
bash(command="echo 'content' > file.txt")  # 应该用 write_file
```

---

## 五、并行工具调用

### 原则

**独立的工具调用应该并行执行**

### 示例

```python
# 需要读取多个文件
# ✓ 并行调用
read_file(file_path="file1.py")
read_file(file_path="file2.py")
read_file(file_path="file3.py")

# 需要搜索和读取
# ✓ 并行调用
search_web(query_list=["topic1"])
read_file(file_path="config.py")
```

### 注意

- 有依赖关系的操作必须顺序执行
- 修改同一文件的操作不能并行

---

## 六、工具调用错误处理

### 常见错误

1. **文件不存在**
   - 先检查路径是否正确
   - 确认文件是否已创建

2. **权限不足**
   - 检查文件权限
   - 确认操作是否被允许

3. **参数错误**
   - 检查参数格式
   - 确认必填参数

### 错误处理流程

```
错误发生 → 分析错误信息 → 确定原因 → 
制定方案 → 向用户说明 → 等待确认 → 重试
```
