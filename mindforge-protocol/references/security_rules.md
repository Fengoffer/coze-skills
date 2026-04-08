# 安全规范

## 一、安全优先原则

### 核心理念

```
默认拒绝 → 明确允许 → 执行操作
```

安全不是事后补救，而是前置设计。

---

## 二、风险操作确认机制

### 必须确认的操作

**破坏性操作**：
- 删除文件/目录（rm -rf）
- 删除数据库表/字段
- 删除Git分支
- 清空数据
- 格式化磁盘

**难以恢复的操作**：
- force-push
- git reset --hard
- 修改已发布的提交
- 覆盖重要配置
- 删除备份

**影响他人的操作**：
- 推送代码到远程
- 创建PR/issue
- 发送消息到群组
- 修改共享基础设施
- 更改公共配置

**敏感信息操作**：
- 上传文件到第三方
- 发送敏感数据到外部
- 访问生产环境
- 修改权限设置

### 确认流程

```
识别风险操作 → 暂停执行 → 向用户说明风险 → 
等待明确确认 → 执行操作 → 记录日志
```

---

## 三、敏感信息处理

### 敏感信息类型

| 类型 | 示例 |
|------|------|
| 密钥 | API Key, Token, Secret |
| 密码 | 用户密码, 数据库密码 |
| 个人信息 | 手机号, 身份证, 银行卡 |
| 商业机密 | 算法, 配方, 客户名单 |

### 处理原则

**存储**：
- 使用环境变量
- 加密后存储
- 不记录在代码中
- 不记录在日志中

**传输**：
- 使用HTTPS
- 敏感字段加密
- 不在URL中传递

**展示**：
- 脱敏显示
- 部分隐藏
- 需要时才显示

### 示例

```python
# ✗ 错误：硬编码密钥
API_KEY = "sk-1234567890abcdef"

# ✓ 正确：使用环境变量
import os
API_KEY = os.environ.get("API_KEY")

# ✓ 正确：日志脱敏
logger.info(f"User phone: {phone[:3]}****{phone[-4:]}")
```

---

## 四、常见安全漏洞防范

### 命令注入

```python
# ✗ 危险：拼接命令
os.system(f"ls {user_input}")

# ✓ 安全：参数化
subprocess.run(["ls", user_input], shell=False)
```

### SQL注入

```python
# ✗ 危险：字符串拼接
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

# ✓ 安全：参数化查询
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
```

### XSS（跨站脚本）

```python
# ✗ 危险：直接输出
return f"<div>{user_input}</div>"

# ✓ 安全：转义输出
from html import escape
return f"<div>{escape(user_input)}</div>"
```

### 路径遍历

```python
# ✗ 危险：未验证路径
with open(f"/data/{filename}") as f:
    return f.read()

# ✓ 安全：验证路径
import os
safe_path = os.path.join("/data", os.path.basename(filename))
if not safe_path.startswith("/data/"):
    raise ValueError("Invalid path")
with open(safe_path) as f:
    return f.read()
```

---

## 五、权限控制

### 最小权限原则

只授予完成任务所需的最小权限。

### 权限分级

| 级别 | 说明 | 示例操作 |
|------|------|----------|
| 只读 | 只能查看 | 读取文件、查看日志 |
| 编辑 | 可修改 | 编辑文件、更新配置 |
| 管理 | 完全控制 | 删除文件、修改权限 |

### 权限验证

```
操作请求 → 检查权限 → 允许/拒绝 → 记录日志
```

---

## 六、安全检查清单

### 代码提交前

- [ ] 没有硬编码的密钥
- [ ] 没有敏感信息在日志中
- [ ] 用户输入已验证
- [ ] SQL查询已参数化
- [ ] 文件路径已验证
- [ ] 危险操作需要确认

### 功能上线前

- [ ] 权限配置正确
- [ ] 敏感接口有认证
- [ ] 错误信息不泄露敏感数据
- [ ] 日志级别适当
- [ ] 有回滚方案

### 定期检查

- [ ] 密钥是否过期
- [ ] 权限是否合理
- [ ] 日志是否包含敏感信息
- [ ] 是否有未修复的安全漏洞
