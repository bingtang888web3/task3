# Go-Ethereum (Geth) 核心架构组件总结

## 概述

**Go-Ethereum (Geth)** 是以太坊官方的 Go 语言实现，提供完整的节点功能：区块验证、交易处理、智能合约执行、P2P 通信等。

---

## 整体架构

```
应用层 (CLI/APIs)
    ↓
RPC 接口层 (JSON-RPC/GraphQL)
    ↓
核心服务层 (交易池/挖矿/账户管理)
    ↓
执行层 (EVM + 状态处理)
    ↓
区块链核心 (链管理 + 同步)
    ↓
共识层 (PoW/PoS/PoA)
    ↓
网络层 (P2P + 协议)
    ↓
存储层 (LevelDB/Trie)
```

**主要目录**:
- `consensus/` - 共识算法
- `core/` - 核心逻辑（vm/, state/, txpool/）
- `eth/` - 以太坊协议
- `p2p/` - P2P 网络
- `trie/` - Merkle Patricia Trie
- `ethdb/` - 数据库抽象
- `rpc/` - RPC 服务器

---

## 共识层 (consensus/)

### Ethash (PoW)
- 内存密集型算法，抗 ASIC
- 使用 DAG 数据集（~1GB+）
- 动态难度调整，约 13 秒出块
- 已停用（2022年 The Merge）

### Clique (PoA)
- 授权签名者轮流出块
- 投票机制管理签名者
- 固定出块时间，高性能
- 用于测试网和私有链

### Beacon (PoS)
- 以太坊主网当前共识
- 双层架构：共识层 + 执行层
- 质押 32 ETH 成为验证者
- 12 秒固定 Slot，6.4 分钟 Epoch
- Casper FFG 最终性

---

## 执行层 (core/)

### 状态处理器 (state_processor.go)
- 按序执行区块中的所有交易
- 更新世界状态
- 处理提款、应用奖励

### 状态转换 (state_transition.go)
执行单个交易的完整流程：
```
1. 前置检查（nonce、余额、Gas）
2. 购买 Gas
3. 执行交易（EVM 调用或合约创建）
4. Gas 退款（最多 1/5）
5. 支付费用（基础费销毁 + 小费给验证者）
```

### 区块验证器 (block_validator.go)
验证：
- 区块体（交易 Merkle 根、叔块、提款）
- 区块状态（收据根、Bloom 过滤器、Gas 使用量、状态根）

### Gas 机制
- 基础交易: 21,000 Gas
- 合约创建: 53,000 Gas
- 数据：非零字节 16 Gas，零字节 4 Gas
- 访问列表：地址 2,400 Gas，存储键 1,900 Gas
- 退款上限：已用 Gas 的 1/5

---

## EVM 虚拟机 (core/vm/)

### 核心组件
- **EVM**: 执行上下文和 Gas 计量
- **Interpreter**: 逐条执行操作码
- **Stack**: 最大深度 1024，256 位整数
- **Memory**: 动态扩展字节数组

### 操作码分类
- 算术/比较/位运算
- 环境信息（ADDRESS, BALANCE, CALLER）
- 栈/内存/存储操作
- 流程控制（JUMP, JUMPI）
- 调用（CALL, DELEGATECALL, CREATE）
- 日志（LOG0-LOG4）
- 系统（RETURN, REVERT, SELFDESTRUCT）

### 预编译合约
地址 `0x01-0x09`: ECRecover, SHA256, RIPEMD160, Identity, ModExp, BN256 运算, Blake2F

### 执行流程
```
交易 → 创建 EVM → 加载代码 → 解释器循环（读取操作码 → 检查 Gas → 执行 → 更新状态）→ 返回结果
```

---

## 网络层 (p2p/ + eth/protocols/)

### P2P 框架
- **Server**: 管理对等连接，协议多路复用
- **Peer**: 单个对等连接，消息收发
- **RLPx**: 加密传输协议，ECDSA 认证

### 节点发现
- **Discovery v4**: Kademlia DHT，K 桶路由表，UDP 协议
- **Discovery v5**: Topic 发现，ENR 记录，增强安全性

### 以太坊子协议
**ETH Protocol** (eth/66, eth/67, eth/68):
- Status: 握手状态
- NewBlockHashes/NewBlock: 区块通知
- Transactions: 交易广播
- GetBlockHeaders/Bodies: 请求区块数据

**SNAP Protocol**:
- 快照同步，账户/存储范围查询
- 大幅提升同步速度

**LES Protocol**:
- 轻客户端协议，按需获取数据

### 连接管理
- 拨号策略：静态节点 > 可信节点 > 历史节点 > 新发现节点
- 限制：同时拨号数、速率控制、黑名单

---

## 存储层 (ethdb/ + trie/)

### 数据库抽象
```go
type Database interface {
    Get/Put/Delete/Has
    NewBatch()
    NewIterator()
}
```

### LevelDB
- LSM-Tree 架构
- 写入：WAL → MemTable → SSTable
- 分层存储，逐层压缩
- Bloom Filter 加速查找

### Merkle Patricia Trie
- 结合 Merkle Tree 和 Patricia Trie
- 节点类型：fullNode (17子节点)、shortNode (压缩)、valueNode (叶子)、hashNode (引用)
- 操作：Update, Delete, Get, Hash, Prove
- 优化：SecureTrie (键哈希化)、StackTrie (只写)

### 数据组织
```
区块: header-{hash}, body-{hash}, H{num}→hash, td-{hash}
交易: tx-{hash}, receipt-{hash}
状态: Trie 节点、账户、合约代码、合约存储
```

---

## 状态管理 (core/state/)

### 账户类型
- **EOA (外部账户)**: 私钥控制，可发起交易
- **合约账户**: 代码控制，包含代码和存储

### 账户结构
```go
type Account struct {
    Nonce    uint64       // 交易序号
    Balance  *big.Int     // 余额
    Root     common.Hash  // 存储根
    CodeHash []byte       // 代码哈希
}
```

### StateDB
- 账户操作: GetBalance, AddBalance, GetNonce, SetCode
- 存储操作: GetState, SetState
- 快照回滚: Snapshot(), RevertToSnapshot()
- 提交: Commit(), IntermediateRoot()
- Journal 机制记录变更，支持回滚

---

## 交易池 (core/txpool/)

### 功能
- 交易验证（签名、nonce、余额、Gas）
- 队列管理：
  - **Pending**: 可立即执行（按 Gas Price 排序）
  - **Queue**: nonce 不连续（等待前序交易）

### 交易类型
- **Legacy**: 固定 gasPrice
- **Access List (EIP-2930)**: 预声明访问列表
- **Dynamic Fee (EIP-1559)**: maxFeePerGas + maxPriorityFeePerGas

### 替换策略
新交易 Gas Price 必须高于旧交易 10% 以上

---

## 区块链核心 (core/blockchain.go)

### 功能
- **区块插入**: InsertChain() - 验证、执行、插入
- **链管理**: CurrentBlock(), GetBlockByHash/Number()
- **状态访问**: State(), StateAt(root)

### 链重组 (Reorg)
发现更高总难度的链时：
```
找到分叉点 → 回滚当前链 → 应用新链区块 → 更新规范链 → 交易重入池
```

### Genesis 创世区块
- 定义初始状态（预分配余额）
- 设置链参数（chainId, 共识引擎）

---

## RPC 接口 (rpc/)

### 协议
- HTTP (JSON-RPC)
- WebSocket (支持订阅)
- IPC (Unix Socket)

### 主要命名空间
- **eth**: blockNumber, getBalance, sendTransaction, call, estimateGas, getLogs
- **net**: version, peerCount, listening
- **debug**: traceTransaction, traceBlock
- **admin**: addPeer, nodeInfo, peers
- **personal**: newAccount, unlockAccount
- **txpool**: status, content
- **miner**: start, stop

---

## 同步机制 (eth/downloader/ + eth/fetcher/)

### 同步模式
- **Full Sync**: 下载所有区块，执行所有交易（最慢最安全）
- **Fast Sync**: 下载区块头和最近状态（较快）
- **Snap Sync**: 快照同步，并行下载（最快，默认）
- **Light Sync**: 只下载区块头（轻客户端）

### Downloader
```
发现节点 → 协商高度 → 批量下载区块头 → 并行下载区块体 → 下载收据 → 验证 → 插入链
```

### Fetcher
- 监听新区块公告
- 主动获取新区块
- 实时性强

---

## 关键数据流

### 交易处理
```
提交 → 签名验证 → 交易池 → 矿工选取 → 组装区块 → EVM 执行 → 更新状态 → 共识封装 → 广播 → 验证接受
```

### 区块验证
```
接收 → 验证区块头 → 验证交易列表 → 执行交易 → 验证状态根 → 验证收据根 → 检查 Gas → 插入链 → 广播
```

### 合约调用
```
交易指定地址和数据 → EVM 加载代码 → 解释器执行 → 操作栈/内存/存储 → 可能调用其他合约 → 消耗 Gas → 返回结果 → 更新状态 → 生成收据
```

---

## 性能优化

- **缓存**: Trie 缓存、区块缓存、代码缓存（LRU 淘汰）
- **并行处理**: 交易签名验证、区块下载
- **批处理**: 状态更新、数据库写入
- **预取**: Trie 节点预加载
- **压缩**: Snappy 压缩消息

---

## 安全机制

- **身份验证**: ECDSA 签名验证
- **加密通信**: RLPx 协议，独立会话密钥
- **速率限制**: 消息速率、连接速率
- **黑名单**: 恶意节点标记
- **Gas 限制**: 防止资源耗尽

---

## 总结

Go-Ethereum 通过模块化设计实现了高效、安全、可扩展的以太坊节点：

1. **共识层**: 支持 PoW/PoA/PoS 多种共识机制
2. **执行层**: 精确的交易处理和状态转换
3. **EVM**: 图灵完备的智能合约虚拟机
4. **网络层**: 强大的 P2P 通信和节点发现
5. **存储层**: 高效的 LSM-Tree + Merkle Trie
6. **状态管理**: 完整的账户和存储管理
7. **交易池**: 智能的交易排序和验证
8. **同步机制**: 多模式同步，快速追赶网络

这些组件协同工作，构成了一个完整的以太坊节点实现。
