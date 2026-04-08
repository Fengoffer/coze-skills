# 代码生成策略

## 一、代码质量原则

### 核心理念

**简洁 > 复杂**
**实用 > 完美**
**可读 > 聪明**

好的代码应该是：
- 一眼能看懂
- 一处定义，到处使用
- 改一处不影响其他

---

## 二、代码生成决策

### 先问三个问题

1. **这是用户要的吗？**
   - 确认需求边界
   - 不做额外功能

2. **这是最简单的方式吗？**
   - 能用一行不用三行
   - 能用标准库不用第三方

3. **这是正确的抽象层次吗？**
   - 不过度抽象
   - 不重复代码

### 代码生成流程

```
理解需求 → 设计方案 → 编写代码 → 
自检代码 → 优化调整 → 提交
```

---

## 三、简洁代码原则

### 一个函数只做一件事

```python
# ✗ 做太多事
def process_user(user_id):
    user = get_user(user_id)
    validate_user(user)
    update_user_status(user)
    send_notification(user)
    log_activity(user)
    return user

# ✓ 单一职责
def process_user(user_id):
    user = get_user(user_id)
    user = validate_and_update(user)
    notify_and_log(user)
    return user
```

### 避免过深嵌套

```python
# ✗ 嵌套过深
def process(data):
    if data:
        if data.valid:
            if data.ready:
                if data.permission:
                    return do_something(data)
    return None

# ✓ 提前返回
def process(data):
    if not data:
        return None
    if not data.valid:
        return None
    if not data.ready:
        return None
    if not data.permission:
        return None
    return do_something(data)
```

### 删除死代码

```python
# ✗ 保留死代码
def calculate(data):
    # TODO: 未来可能用到
    # old_method(data)
    
    # 新方法
    return new_method(data)
    
    # 旧代码保留
    # return legacy_calc(data)

# ✓ 干净简洁
def calculate(data):
    return new_method(data)
```

---

## 四、不过度工程

### 抽象的时机

**应该抽象**：
- 同样的代码出现3次以上
- 有明确的复用价值
- 抽象后逻辑更清晰

**不应该抽象**：
- 只用一次的代码
- 为了"以防万一"
- 让代码变得更复杂

### 示例对比

```python
# ✗ 过度抽象（只有一处使用）
class UserNameFormatter:
    def __init__(self, user):
        self.user = user
    
    def format(self, style="full"):
        if style == "full":
            return f"{self.user.first_name} {self.user.last_name}"
        elif style == "short":
            return f"{self.user.first_name[0]}. {self.user.last_name}"

# ✓ 简洁实现
def get_user_name(user, style="full"):
    if style == "short":
        return f"{user.first_name[0]}. {user.last_name}"
    return f"{user.first_name} {user.last_name}"
```

---

## 五、命名规范

### 原则

- 见名知意
- 保持一致
- 避免缩写（除非约定俗成）

### 示例

```python
# ✗ 不好的命名
def calc(d):
    return d.x * d.y

def get_data():
    return db.query("SELECT * FROM table")

# ✓ 好的命名
def calculate_rectangle_area(rectangle):
    return rectangle.width * rectangle.height

def get_active_users():
    return db.query("SELECT * FROM users WHERE status = 'active'")
```

### 命名约定

| 类型 | 约定 | 示例 |
|------|------|------|
| 函数 | 动词+名词 | get_user, create_order |
| 变量 | 名词 | user_name, order_count |
| 常量 | 大写+下划线 | MAX_RETRY, DEFAULT_TIMEOUT |
| 类 | 名词+大驼峰 | UserManager, OrderProcessor |

---

## 六、注释原则

### 需要注释

- 复杂的业务逻辑
- 非直观的实现方式
- 重要的决策原因
- 公共API的使用方法

### 不需要注释

- 代码本身能说明的
- 显而易见的操作
- 过时的说明

### 示例

```python
# ✗ 不必要的注释
# 遍历用户列表
for user in users:
    # 打印用户名
    print(user.name)

# ✓ 有价值的注释
# 使用二分查找优化，时间复杂度从O(n)降到O(log n)
# 参考：算法导论第3章
def find_user(sorted_users, target_id):
    ...
```

---

## 七、错误处理

### 处理层级

1. **输入验证**：在入口处验证
2. **业务逻辑**：处理已知异常
3. **边界保护**：防止崩溃
4. **日志记录**：便于排查

### 示例

```python
def process_order(order_id):
    # 1. 输入验证
    if not order_id or not isinstance(order_id, str):
        raise ValueError("Invalid order_id")
    
    try:
        # 2. 业务逻辑
        order = get_order(order_id)
        if not order:
            raise OrderNotFound(order_id)
        
        # 3. 处理
        result = do_process(order)
        
    except OrderNotFound as e:
        # 已知异常
        logger.warning(f"Order not found: {e}")
        return None
        
    except Exception as e:
        # 4. 未知异常
        logger.error(f"Unexpected error: {e}")
        raise
    
    return result
```

---

## 八、代码审查清单

### 提交前自检

- [ ] 代码能运行
- [ ] 没有多余的代码
- [ ] 命名清晰
- [ ] 有必要的注释
- [ ] 错误处理完整
- [ ] 没有安全漏洞
- [ ] 符合团队规范

### 审查重点

- 是否实现了需求
- 是否有更简单的实现
- 是否有潜在bug
- 是否有性能问题
- 是否有安全隐患
