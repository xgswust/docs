# TimelockController 操作指南

## 概述

本文档说明如何通过 SafeProxy 与 TimelockController 合约交互，完成提案的提交、执行和取消操作。

---

## 一、提交提案（Schedule）

### 操作步骤

1. **进入 SafeProxy 操作页面**
   - 连接具有 `schedule` 权限的钱包地址

2. **确定合约信息**
   - 确定操作的 TimelockController 合约地址

3. **选择操作函数**
   - 选择函数：`schedule`
   - 函数签名：`schedule(address, uint256, bytes, bytes32, bytes32, uint256)`

### 参数说明

| 参数名 | 说明 | 示例/备注 |
|--------|------|---------|
| address | 目标合约地址 | 如：Vault 合约地址 |
| uint256 (value) | 转账的 Native 代币金额 | 默认为 0，管理函数不需要转账 |
| bytes | 调用数据编码 | 由 calldata-gen 工具生成 |
| bytes32 | 前置条件（predecessor） | 由 calldata-gen 工具生成 |
| bytes32 | 盐值（salt） | 由 calldata-gen 工具生成 |
| uint256 | 执行延迟时间 | 必须大于等于合约部署时设置的最小延迟时间 |

### 获取 data、predecessor、salt 参数

1. **打开 Calldata 生成工具**
   - 访问：https://calldata-gen.vercel.app/

2. **生成参数**
   - 选择要操作的函数（如：allowTarget）
   - 填写正确的函数参数
   - 工具自动生成 `data`、`predecessor`、`salt` 三个参数

3. **保存参数**
   - 可使用页面下载功能保存参数
   - 或在浏览器中查找交易记录，复制相关参数

### 时间延迟设置

- 合约部署时会指定最小延迟时间（如：30 分钟）
- 此参数的设置**必须大于等于**最小延迟时间
- 设置后，操作进入等待期，在延迟时间过后才能执行

---

## 二、执行提案（Execute）

### 操作步骤

1. **进入 SafeProxy 操作页面**
   - 连接具有 `execute` 权限的钱包地址

2. **确定合约信息**
   - 确定操作的 TimelockController 合约地址

3. **选择操作函数**
   - 选择函数：`execute`
   - 函数签名：`execute(address, uint256, bytes, bytes32, bytes32)`

### 参数说明

| 参数名 | 说明 | 注意事项 |
|--------|------|--------|
| address | 目标合约地址 | 与 schedule 时填写的地址保持一致 |
| uint256 | 转账的 Native 代币金额 | 与 schedule 时的值保持一致 |
| bytes | 调用数据编码 | **必须与 schedule 时的值完全一致** |
| bytes32 | 前置条件（predecessor） | **必须与 schedule 时的值完全一致** |
| bytes32 | 盐值（salt） | **必须与 schedule 时的值完全一致** |

### 执行前提条件

- 延迟时间已过期
- 提案未被取消
- 执行者拥有 `execute` 权限

---

## 三、取消提案（Cancel）

### 操作步骤

1. **进入 SafeProxy 操作页面**
   - 连接具有 `cancel` 权限的钱包地址

2. **确定合约信息**
   - 确定操作的 TimelockController 合约地址

3. **选择操作函数**
   - 选择函数：`cancel`
   - 函数签名：`cancel(bytes32 id)`

### 获取提案 ID

通过调用合约的 `hashOperation` 方法生成提案 ID：

```solidity
hashOperation(
    address target,
    uint256 value,
    bytes calldata data,
    bytes32 predecessor,
    bytes32 salt
) public pure virtual returns (bytes32 hash)
```

**参数说明：**
- `target`：目标合约地址
- `value`：转账金额
- `data`：调用数据编码
- `predecessor`：前置条件
- `salt`：盐值

**重要提示：** 参数必须与原提案（schedule）时填写的值**完全保持一致**，**不需要**包括延迟参数。

### 取消时间窗口

- 在提案的等待期内可以取消
- 一旦过了延迟时间且未被取消，提案可被执行

---

## 四、数据参数验证

### 验证 Data 编码

1. **打开 Calldata 生成工具**
   - 访问：https://calldata-gen.vercel.app/

2. **解码参数**
   - 选择操作所在的区块链（如：以太坊）
   - 选择操作的合约地址
   - 输入需要验证的 `data` 编码

3. **查看解码结果**
   - 工具会显示调用的具体函数及参数
   - 确认参数是否正确

### 验证时机

- 执行前进行验证，确保 data 编码正确
- 若编码有误，回到 schedule 阶段重新生成参数

---

## 五、完整操作流程示例

### 场景：修改 Vault 合约的 allowTarget 白名单

#### 步骤 1：生成参数（Calldata 工具）

1. 访问 https://calldata-gen.vercel.app/
2. 选择函数：allowTarget
3. 填写参数：目标地址、新白名单
4. 工具生成：data、predecessor、salt
5. 下载或复制参数

#### 步骤 2：提交提案（Schedule）

1. 打开 SafeProxy 界面
2. 连接 schedule 权限钱包
3. 选择函数：schedule
4. 填写参数：
   - address = Vault 合约地址
   - uint256 = 0
   - bytes = 上面生成的 data
   - bytes32 = predecessor
   - bytes32 = salt
   - uint256 = 设置延迟时间（如 30 分钟）
5. 确认交易

#### 步骤 3：等待延迟期

- 等待设定的时间过期

#### 步骤 4：执行提案（Execute）

1. 打开 SafeProxy 界面
2. 连接 execute 权限钱包
3. 选择函数：execute
4. 填写参数（与 schedule 时保持一致）：
   - address = Vault 合约地址
   - uint256 = 0
   - bytes = 同上的 data
   - bytes32 = 同上的 predecessor
   - bytes32 = 同上的 salt
5. 确认交易

#### 步骤 5（可选）：取消提案（Cancel）

如需取消，在延迟期内：

1. 打开 SafeProxy 界面
2. 连接 cancel 权限钱包
3. 使用 hashOperation 计算提案 ID
4. 选择函数：cancel
5. 填写参数：
   - bytes32 = 计算得出的提案 ID
6. 确认交易

---

## 六、常见问题

### Q1：为什么执行失败？

**可能原因：**
- 延迟时间未过期
- 参数与 schedule 不一致
- 钱包无 execute 权限
- 提案已被取消

**解决方案：**
- 检查时间是否足够
- 对比 schedule 时的参数
- 验证钱包权限
- 确认提案状态

### Q2：如何验证 data 编码是否正确？

使用 Calldata 工具的解码功能：
1. 进入 https://calldata-gen.vercel.app/
2. 选择对应链和合约
3. 输入 data 进行解码
4. 确认显示的函数和参数正确

### Q3：延迟时间设置错误怎么办？

**处理方式：**
- 在等待期内，使用 cancel 函数取消提案
- 重新提交新的提案，设置正确的延迟时间

### Q4：predecessor 和 salt 有什么作用？

- **predecessor**：前置条件，用于依赖关系处理，通常为 0
- **salt**：盐值，用于增加提案 ID 的唯一性，防止哈希碰撞

---

## 七、重要提示

⚠️ **关键信息：**

1. **参数一致性**：schedule 和 execute 的 data、predecessor、salt **必须完全一致**
2. **权限管理**：确保钱包拥有对应操作的权限
3. **时间设置**：延迟时间必须 **≥** 合约部署设定的最小延迟
4. **数据验证**：执行前使用工具验证 data 编码，避免错误调用
5. **记录保存**：妥善保存提案参数，便于后续查询和执行
6. **测试网验证**：在主网操作前，建议在测试网先行验证流程

---

## 相关链接

- **Calldata 生成工具**：https://calldata-gen.vercel.app/
- **SafeProxy 文档**：[参考官方文档]
- **TimelockController 合约标准**：[参考 OpenZeppelin 文档]

---

**文档版本**：1.0  
**最后更新**：2026-06-03
