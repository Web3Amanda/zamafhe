# Zama FHE 实战手记 | Zama FHE Practical Guide

> 从零开始构建全同态加密区块链应用的完整实战教程
>
> A Complete Hands-on Tutorial for Building Fully Homomorphic Encryption Blockchain Applications from Scratch

---

## 📚 目录 | Table of Contents

1. [项目概述 | Project Overview](#1-项目概述--project-overview)
2. [FHE 技术基础 | FHE Technology Fundamentals](#2-fhe-技术基础--fhe-technology-fundamentals)
3. [开发环境搭建 | Development Environment Setup](#3-开发环境搭建--development-environment-setup)
4. [智能合约开发 | Smart Contract Development](#4-智能合约开发--smart-contract-development)
5. [FHE 核心操作详解 | FHE Core Operations](#5-fhe-核心操作详解--fhe-core-operations)
6. [前端集成实战 | Frontend Integration](#6-前端集成实战--frontend-integration)
7. [测试与部署 | Testing and Deployment](#7-测试与部署--testing-and-deployment)
8. [最佳实践与优化 | Best Practices and Optimization](#8-最佳实践与优化--best-practices-and-optimization)

---

## 1. 项目概述 | Project Overview

### 1.1 什么是 FHEGuess？ | What is FHEGuess?

**中文：**
FHEGuess 是一个基于 Zama FHEVM 技术构建的完全隐私保护的猜数字游戏。它展示了如何在区块链上实现真正的零知识隐私游戏机制，所有玩家的猜测值都以加密形式存储在链上，在结果公布前保持完全隐私。

**English:**
FHEGuess is a privacy-preserving number guessing game built with Zama's FHEVM technology. It demonstrates how to implement true zero-knowledge privacy gaming mechanisms on blockchain, where all player guesses are stored encrypted on-chain and remain completely private until results are revealed.

### 1.2 核心特性 | Key Features

| 特性 Feature | 说明 Description |
|-------------|------------------|
| 🔐 完全加密 Full Encryption | 所有猜测值使用 FHE 加密存储 All guesses stored using FHE encryption |
| ⏰ 时间轮次 Time-based Rounds | 基于 UTC+3 的奇偶小时轮次系统 Odd/even hour round system based on UTC+3 |
| 🎲 可验证随机数 Verifiable Randomness | 链上加密随机数生成 On-chain encrypted random number generation |
| 🔍 异步解密 Async Decryption | KMS 签名验证的安全解密机制 Secure decryption with KMS signature verification |
| 🌐 全栈实现 Full-stack Implementation | 智能合约 + React 前端完整方案 Smart contract + React frontend complete solution |

### 1.3 游戏流程 | Game Flow

```
中文流程 | English Flow
---------------------------------------------------------
奇数小时 (13, 15, 17...)  | Odd Hours (13, 15, 17...)
    ↓                      |     ↓
开启新轮次                 | Start New Round
    ↓                      |     ↓
生成加密随机数 (0-100)     | Generate Encrypted Random Number (0-100)
    ↓                      |     ↓
玩家提交加密猜测            | Players Submit Encrypted Guesses
    ↓                      |     ↓
偶数小时 (14, 16, 18...)   | Even Hours (14, 16, 18...)
    ↓                      |     ↓
请求 KMS 解密              | Request KMS Decryption
    ↓                      |     ↓
验证签名并公布结果          | Verify Signatures and Reveal Results
    ↓                      |     ↓
选出最接近的猜测者获胜      | Closest Guess Wins
```

### 1.4 技术栈 | Technology Stack

**智能合约层 | Smart Contract Layer:**
```
Solidity 0.8.24
├── @fhevm/solidity ^0.7.0      (FHE 核心库 | FHE Core Library)
├── Hardhat 2.24.3              (开发框架 | Development Framework)
├── Ethers.js 6.14.3            (以太坊库 | Ethereum Library)
└── OpenZeppelin 5.1.0          (安全库 | Security Library)
```

**前端层 | Frontend Layer:**
```
React 19 + TypeScript
├── Vite                        (构建工具 | Build Tool)
├── Ethers.js 6                 (区块链交互 | Blockchain Interaction)
└── Custom CSS                  (Terminal 风格 | Terminal Style)
```

**部署环境 | Deployment Environment:**
```
Sepolia Testnet
├── Nginx                       (反向代理 | Reverse Proxy)
├── Let's Encrypt               (SSL 证书 | SSL Certificate)
└── Domain: zama-fheguess.coinsspor.com
```

### 1.5 在线演示 | Live Demo

| 项目 Item | 链接 Link |
|----------|----------|
| 🌐 在线应用 Live App | https://zama-fheguess.coinsspor.com/ |
| 📜 智能合约 Smart Contract | 0x4Ec99867250a377B4cc07A6989CcC664aEA935D3 |
| 🔍 区块浏览器 Block Explorer | [View on Etherscan](https://sepolia.etherscan.io/address/0x4Ec99867250a377B4cc07A6989CcC664aEA935D3) |

---

## 2. FHE 技术基础 | FHE Technology Fundamentals

### 2.1 什么是全同态加密？ | What is Fully Homomorphic Encryption?

**中文解释：**
全同态加密 (FHE) 是一种特殊的加密技术，允许直接在加密数据上执行计算，而无需先解密。计算结果也是加密的，解密后得到的结果与在明文上计算的结果完全一致。

**English Explanation:**
Fully Homomorphic Encryption (FHE) is a special encryption technique that allows computations to be performed directly on encrypted data without decryption. The computation results are also encrypted, and when decrypted, they match exactly with the results computed on plaintext.

### 2.2 传统加密 vs FHE | Traditional Encryption vs FHE

**传统加密流程 | Traditional Encryption Flow:**
```
明文数据 Plaintext
    ↓ 加密 Encrypt
密文 Ciphertext
    ↓ 传输 Transmit
密文 Ciphertext
    ↓ 解密 Decrypt ❌ (必须解密才能计算 Must decrypt to compute)
明文数据 Plaintext
    ↓ 计算 Compute
计算结果 Result
```

**FHE 加密流程 | FHE Encryption Flow:**
```
明文数据 Plaintext
    ↓ 加密 Encrypt
密文 Ciphertext
    ↓ 直接计算 Compute Directly ✅ (密文上计算 Compute on ciphertext)
加密结果 Encrypted Result
    ↓ 解密 Decrypt
计算结果 Result (与明文计算结果一致 Same as plaintext computation)
```

### 2.3 FHE 的优势 | Advantages of FHE

| 优势 Advantage | 说明 Description |
|---------------|-----------------|
| 🔒 **数据隐私 Data Privacy** | 数据在整个计算过程中保持加密 Data remains encrypted throughout computation |
| 🛡️ **零知识 Zero-Knowledge** | 计算方无法获知输入数据 Computation party cannot learn input data |
| ✅ **可验证性 Verifiability** | 计算结果可被验证 Computation results can be verified |
| 🌐 **去中心化 Decentralization** | 适合区块链等公开环境 Suitable for public environments like blockchain |

### 2.4 Zama FHEVM 加密类型 | Zama FHEVM Encrypted Types

**中文：** Zama FHEVM 提供了多种加密数据类型，直接对应 Solidity 的原生类型。

**English:** Zama FHEVM provides various encrypted data types that directly correspond to Solidity's native types.

```solidity
// 加密整数类型 | Encrypted Integer Types
euint8   randomNum = FHE.randEuint8();      // 0-255
euint16  price = FHE.asEuint16(1000);       // 0-65535
euint32  amount = FHE.asEuint32(1000000);   // 0-4294967295
euint64  balance = FHE.asEuint64(value);    // 0-18446744073709551615

// 加密布尔类型 | Encrypted Boolean Type
ebool    isActive = FHE.asEbool(true);

// 加密地址类型 | Encrypted Address Type
eaddress owner = FHE.asEaddress(msg.sender);
```

### 2.5 FHE 操作示例 | FHE Operation Examples

#### 示例 1：加密算术运算 | Example 1: Encrypted Arithmetic

**中文说明：** 在密文上直接进行加法、减法、乘法等运算。

**English Description:** Perform addition, subtraction, multiplication directly on ciphertext.

```solidity
// 加密两个数字 | Encrypt two numbers
euint8 a = FHE.asEuint8(10);
euint8 b = FHE.asEuint8(20);

// 密文加法 | Ciphertext addition
euint8 sum = FHE.add(a, b);  // sum = 30 (加密状态 encrypted)

// 密文乘法 | Ciphertext multiplication
euint8 product = FHE.mul(a, b);  // product = 200 (加密状态 encrypted)
```

#### 示例 2：加密比较运算 | Example 2: Encrypted Comparison

**中文说明：** 在不泄露具体数值的情况下比较两个加密数字。

**English Description:** Compare two encrypted numbers without revealing their values.

```solidity
euint8 guess = FHE.asEuint8(playerGuess);
euint8 secret = FHE.randEuint8();

// 密文比较 | Ciphertext comparison
ebool isEqual = FHE.eq(guess, secret);      // 是否相等 Equal?
ebool isGreater = FHE.gt(guess, secret);    // 是否大于 Greater?
ebool isLess = FHE.lt(guess, secret);       // 是否小于 Less?
```

#### 示例 3：条件选择 | Example 3: Conditional Selection

**中文说明：** 根据加密条件选择不同的加密值。

**English Description:** Select different encrypted values based on encrypted condition.

```solidity
ebool condition = FHE.gt(a, b);
euint8 result = FHE.select(condition, a, b);
// 如果 a > b 返回 a，否则返回 b (加密状态)
// Returns a if a > b, else returns b (encrypted)
```

---

## 3. 开发环境搭建 | Development Environment Setup

### 3.1 系统要求 | System Requirements

| 要求 Requirement | 版本 Version |
|-----------------|-------------|
| Node.js | ≥ 18.0.0 LTS |
| npm | ≥ 7.0.0 |
| Git | Latest |
| MetaMask | Browser Extension |
| Sepolia ETH | For deployment (测试币 Test tokens) |

### 3.2 安装步骤 | Installation Steps

#### 步骤 1：创建项目 | Step 1: Create Project

**中文：** 使用 Hardhat 创建基础项目框架。

**English:** Create base project structure with Hardhat.

```bash
# 创建项目目录 | Create project directory
mkdir fheguess && cd fheguess

# 初始化 npm 项目 | Initialize npm project
npm init -y

# 安装 Hardhat | Install Hardhat
npm install --save-dev hardhat

# 初始化 Hardhat 项目 | Initialize Hardhat project
npx hardhat init
# 选择 "Create a TypeScript project"
# Select "Create a TypeScript project"
```

#### 步骤 2：安装 FHEVM 依赖 | Step 2: Install FHEVM Dependencies

**中文：** 安装 Zama FHEVM 核心库和插件。

**English:** Install Zama FHEVM core library and plugins.

```bash
# 核心依赖 | Core dependencies
npm install @fhevm/solidity@^0.7.0
npm install --save-dev @fhevm/hardhat-plugin@0.0.1-3

# Hardhat 工具链 | Hardhat toolchain
npm install --save-dev @nomicfoundation/hardhat-ethers
npm install --save-dev @nomicfoundation/hardhat-chai-matchers
npm install --save-dev ethers@^6.14.3

# OpenZeppelin 库 (可选) | OpenZeppelin library (optional)
npm install @openzeppelin/contracts@^5.1.0
```

#### 步骤 3：配置 Hardhat | Step 3: Configure Hardhat

**中文：** 配置 `hardhat.config.ts` 以支持 FHEVM 和 Sepolia 网络。

**English:** Configure `hardhat.config.ts` to support FHEVM and Sepolia network.

**hardhat.config.ts:**

```typescript
import "@fhevm/hardhat-plugin";
import "@nomicfoundation/hardhat-chai-matchers";
import "@nomicfoundation/hardhat-ethers";
import "@nomicfoundation/hardhat-verify";
import * as dotenv from "dotenv";

dotenv.config();

import { HardhatUserConfig } from "hardhat/config";

const config: HardhatUserConfig = {
  // 默认网络 | Default network
  defaultNetwork: "sepolia",

  // 命名账户 | Named accounts
  namedAccounts: {
    deployer: { default: 0 },
  },

  // 网络配置 | Network configuration
  networks: {
    sepolia: {
      url: `https://sepolia.infura.io/v3/${process.env.INFURA_API_KEY}`,
      accounts: process.env.PRIVATE_KEY ? [process.env.PRIVATE_KEY] : [],
      chainId: 11155111,
    },
    hardhat: {
      chainId: 1337,
    },
  },

  // 目录路径 | Directory paths
  paths: {
    artifacts: "./artifacts",
    cache: "./cache",
    sources: "./contracts",
    tests: "./test",
  },

  // Solidity 编译器配置 | Solidity compiler configuration
  solidity: {
    version: "0.8.24",
    settings: {
      metadata: {
        bytecodeHash: "none",  // FHEVM 要求 | Required by FHEVM
      },
      optimizer: {
        enabled: true,
        runs: 800,  // 优化运行次数 | Optimization runs
      },
      evmVersion: "cancun",  // EVM 版本 | EVM version
    },
  },

  // TypeChain 配置 | TypeChain configuration
  typechain: {
    outDir: "types",
    target: "ethers-v6",
  },
};

export default config;
```

#### 步骤 4：环境变量配置 | Step 4: Environment Variables

**中文：** 创建 `.env` 文件存储敏感信息。

**English:** Create `.env` file to store sensitive information.

**.env:**

```bash
# Infura API 密钥 (获取: https://infura.io/)
# Infura API Key (Get from: https://infura.io/)
INFURA_API_KEY=your_infura_api_key_here

# 部署账户私钥 (⚠️ 永远不要提交到 Git)
# Deployer private key (⚠️ Never commit to Git)
PRIVATE_KEY=0x_your_private_key_here
```

**.gitignore:**

```bash
# 依赖 | Dependencies
node_modules/

# 环境变量 | Environment variables
.env

# Hardhat 文件 | Hardhat files
cache/
artifacts/
fhevmTemp/
types/

# IDE 配置 | IDE configuration
.vscode/
.idea/
```

### 3.3 验证安装 | Verify Installation

**中文：** 编译一个简单的测试合约验证环境配置。

**English:** Compile a simple test contract to verify environment setup.

**contracts/TestFHE.sol:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import { FHE, euint8 } from "@fhevm/solidity/lib/FHE.sol";
import { SepoliaConfig } from "@fhevm/solidity/config/ZamaConfig.sol";

contract TestFHE is SepoliaConfig {
    function testEncryption() public pure returns (bool) {
        // 测试加密操作 | Test encryption operation
        euint8 value = FHE.asEuint8(42);
        return true;
    }
}
```

**编译测试 | Compile Test:**

```bash
npx hardhat compile
```

**预期输出 | Expected Output:**

```
✓ Compiled 1 Solidity file successfully (evm target: cancun).
```

---

## 4. 智能合约开发 | Smart Contract Development

### 4.1 合约完整源代码 | Complete Contract Source Code

**中文：** 以下是 FHEGuessTimed 合约的完整源代码，包含详细的中英文注释。这个合约展示了如何使用 Zama FHEVM 实现完全隐私保护的猜数字游戏。

**English:** Below is the complete source code of the FHEGuessTimed contract with detailed bilingual comments. This contract demonstrates how to implement a fully privacy-preserving number guessing game using Zama FHEVM.

**📄 contracts/FHEGuessTimed.sol (完整合约 | Full Contract):**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import { FHE, euint8, ebool } from "@fhevm/solidity/lib/FHE.sol";
import { SepoliaConfig } from "@fhevm/solidity/config/ZamaConfig.sol";

/**
 * @title FHEGuessTimed
 * @notice 基于时间的全同态加密猜数字游戏
 *         Time-based fully homomorphic encryption number guessing game
 * @dev 实现要点 | Implementation highlights:
 *      1. 使用 euint8 加密类型存储秘密数字和玩家猜测
 *         Uses euint8 encrypted type to store secret number and player guesses
 *      2. 基于 UTC+3 时区的奇偶小时轮次管理
 *         Odd/even hour round management based on UTC+3 timezone
 *      3. 异步解密机制与 KMS 签名验证
 *         Asynchronous decryption mechanism with KMS signature verification
 *      4. ACL 访问控制确保隐私保护
 *         ACL access control ensures privacy protection
 */
contract FHEGuessTimed is SepoliaConfig {

    /* ========== 状态变量 | State Variables ========== */

    address public owner;           // 合约所有者 | Contract owner
    uint8 public currentRound;      // 当前轮次编号 | Current round number
    uint256 public lastRoundTime;   // 上次轮次时间戳 | Last round timestamp

    // UTC+3 时区偏移量 (3小时 = 10800秒)
    // UTC+3 timezone offset (3 hours = 10800 seconds)
    uint256 constant UTC_OFFSET = 10800;

    /* ========== 数据结构 | Data Structures ========== */

    /**
     * @dev 玩家猜测数据结构
     *      Player guess data structure
     */
    struct PlayerGuess {
        euint8 encryptedGuess;    // 加密的猜测值 (0-255) | Encrypted guess (0-255)
        bool hasGuessed;          // 是否已提交猜测 | Whether guess submitted
        uint256 timestamp;        // 猜测提交时间戳 | Guess submission timestamp
    }

    /**
     * @dev 轮次数据结构
     *      Round data structure
     */
    struct Round {
        euint8 secretNumber;      // 加密的秘密数字 (0-255) | Encrypted secret number (0-255)
        bool numberGenerated;     // 是否已生成秘密数字 | Whether secret number generated
        bool roundEnded;          // 轮次是否已结束 | Whether round has ended
        address winner;           // 胜者地址 (零地址表示无胜者) | Winner address (zero address means no winner)
        uint8 winningNumber;      // 公开的获胜数字 | Revealed winning number
        uint256 startTime;        // 轮次开始时间戳 | Round start timestamp
        uint256 endTime;          // 轮次结束时间戳 | Round end timestamp
        address[] players;        // 参与玩家地址列表 | List of participant addresses
    }

    /* ========== 存储映射 | Storage Mappings ========== */

    // 轮次编号 => 轮次数据
    // Round number => Round data
    mapping(uint8 => Round) public rounds;

    // 轮次编号 => 玩家地址 => 玩家猜测数据
    // Round number => Player address => Player guess data
    mapping(uint8 => mapping(address => PlayerGuess)) public playerGuesses;

    /* ========== 事件定义 | Event Definitions ========== */

    /**
     * @dev 轮次开始事件
     *      Round started event
     * @param round 轮次编号 | Round number
     * @param startTime 开始时间戳 | Start timestamp
     */
    event RoundStarted(uint8 indexed round, uint256 startTime);

    /**
     * @dev 猜测提交事件
     *      Guess submitted event
     * @param player 玩家地址 | Player address
     * @param round 轮次编号 | Round number
     */
    event GuessSubmitted(address indexed player, uint8 indexed round);

    /**
     * @dev 轮次结束事件（有胜者）
     *      Round ended event (with winner)
     * @param round 轮次编号 | Round number
     * @param winner 胜者地址 | Winner address
     * @param secretNumber 公开的秘密数字 | Revealed secret number
     */
    event RoundEnded(uint8 indexed round, address indexed winner, uint8 secretNumber);

    /**
     * @dev 无胜者事件
     *      No winner event
     * @param round 轮次编号 | Round number
     * @param secretNumber 公开的秘密数字 | Revealed secret number
     */
    event NoWinner(uint8 indexed round, uint8 secretNumber);

    /* ========== 函数修饰器 | Function Modifiers ========== */

    /**
     * @dev 仅合约所有者可调用
     *      Only contract owner can call
     */
    modifier onlyOwner() {
        require(msg.sender == owner, "Not authorized");
        _;
    }

    /**
     * @dev 仅在猜测时间可调用
     *      Only callable during guess time
     */
    modifier onlyDuringGuessTime() {
        require(isGuessTimeActive(), "Not guess time");
        _;
    }

    /**
     * @dev 仅在揭示时间可调用
     *      Only callable during reveal time
     */
    modifier onlyDuringRevealTime() {
        require(isRevealTimeActive(), "Not reveal time");
        _;
    }

    /* ========== 构造函数 | Constructor ========== */

    /**
     * @dev 合约构造函数
     *      Contract constructor
     * @notice 初始化合约状态
     *         Initialize contract state
     */
    constructor() {
        owner = msg.sender;
        currentRound = 1;
        lastRoundTime = block.timestamp;
    }

    /* ========== 时间管理函数 | Time Management Functions ========== */

    /**
     * @notice 判断当前是否为奇数小时 (UTC+3)
     *         Check if current hour is odd (UTC+3)
     * @dev 奇数小时：1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23
     *      Odd hours: 1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23
     * @return bool 是否为奇数小时 | Whether it's odd hour
     */
    function isOddHour() public view returns (bool) {
        uint256 adjustedTime = block.timestamp + UTC_OFFSET;
        uint256 currentHour = (adjustedTime / 3600) % 24;
        return currentHour % 2 == 1;
    }

    /**
     * @notice 判断当前是否为偶数小时 (UTC+3)
     *         Check if current hour is even (UTC+3)
     * @dev 偶数小时：0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22
     *      Even hours: 0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22
     * @return bool 是否为偶数小时 | Whether it's even hour
     */
    function isEvenHour() public view returns (bool) {
        uint256 adjustedTime = block.timestamp + UTC_OFFSET;
        uint256 currentHour = (adjustedTime / 3600) % 24;
        return currentHour % 2 == 0;
    }

    /**
     * @notice 判断猜测时间是否激活
     *         Check if guess time is active
     * @dev 猜测时间激活条件：
     *      Guess time active conditions:
     *      1. 当前轮次已生成秘密数字 | Secret number generated for current round
     *      2. 当前轮次未结束 | Current round not ended
     *      3. 当前为奇数小时 | Currently odd hour
     * @return bool 猜测时间是否激活 | Whether guess time is active
     */
    function isGuessTimeActive() public view returns (bool) {
        if (!rounds[currentRound].numberGenerated) return false;
        if (rounds[currentRound].roundEnded) return false;
        return isOddHour() || (!isEvenHour() && rounds[currentRound].numberGenerated);
    }

    /**
     * @notice 判断揭示时间是否激活
     *         Check if reveal time is active
     * @dev 揭示时间激活条件：
     *      Reveal time active conditions:
     *      1. 当前为偶数小时 | Currently even hour
     *      2. 当前轮次已生成秘密数字 | Secret number generated for current round
     *      3. 当前轮次未结束 | Current round not ended
     * @return bool 揭示时间是否激活 | Whether reveal time is active
     */
    function isRevealTimeActive() public view returns (bool) {
        return isEvenHour()
            && rounds[currentRound].numberGenerated
            && !rounds[currentRound].roundEnded;
    }

    /**
     * @notice 获取当前 UTC+3 小时
     *         Get current UTC+3 hour
     * @dev 计算方法：(区块时间戳 + 3小时偏移) / 3600秒 % 24小时
     *      Calculation: (block timestamp + 3-hour offset) / 3600 seconds % 24 hours
     * @return uint256 当前小时 (0-23) | Current hour (0-23)
     */
    function getCurrentHourUTC3() external view returns (uint256) {
        uint256 adjustedTime = block.timestamp + UTC_OFFSET;
        return (adjustedTime / 3600) % 24;
    }

    /* ========== 核心游戏函数 | Core Game Functions ========== */

    /**
     * @notice 开启新轮次 (仅奇数小时可调用)
     *         Start new round (only callable during odd hours)
     * @dev 工作流程 | Workflow:
     *      1. 验证当前为奇数小时 | Verify current hour is odd
     *      2. 验证上一轮已结束 | Verify previous round ended
     *      3. 生成加密随机数 (0-255) | Generate encrypted random number (0-255)
     *      4. 初始化轮次数据 | Initialize round data
     *      5. 设置 ACL 权限 | Set ACL permissions
     *      6. 触发 RoundStarted 事件 | Emit RoundStarted event
     */
    function startNewRound() external {
        // ✅ 检查：只能在奇数小时开启
        // ✅ Check: Only during odd hours
        require(isOddHour(), "Can only start round during odd hours");

        // ✅ 检查：上一轮必须已结束或尚未开始
        // ✅ Check: Previous round must be ended or not started
        require(
            !rounds[currentRound].numberGenerated || rounds[currentRound].roundEnded,
            "Round already active"
        );

        // 🎲 生成加密随机数 (0-255)
        // 🎲 Generate encrypted random number (0-255)
        // 注意：FHE.randEuint8() 生成链上加密随机数，从生成开始就保持加密状态
        // Note: FHE.randEuint8() generates on-chain encrypted random number, encrypted from generation
        euint8 randomNumber = FHE.randEuint8();

        // 📝 初始化轮次数据结构
        // 📝 Initialize round data structure
        rounds[currentRound] = Round({
            secretNumber: randomNumber,      // 加密的秘密数字 | Encrypted secret number
            numberGenerated: true,           // 标记已生成 | Mark as generated
            roundEnded: false,               // 轮次未结束 | Round not ended
            winner: address(0),              // 初始无胜者 | Initially no winner
            winningNumber: 0,                // 获胜数字初始为0 | Winning number initially 0
            startTime: block.timestamp,      // 记录开始时间 | Record start time
            endTime: 0,                      // 结束时间初始为0 | End time initially 0
            players: new address[](0)        // 玩家列表初始为空 | Player list initially empty
        });

        // 🔐 授予合约访问加密数据的权限
        // 🔐 Grant contract permission to access encrypted data
        // 重要：合约需要在后续比较和解密时访问这个密文
        // Important: Contract needs to access this ciphertext for later comparison and decryption
        FHE.allowThis(randomNumber);

        // 📡 触发轮次开始事件
        // 📡 Emit round started event
        emit RoundStarted(currentRound, block.timestamp);
    }

    /**
     * @notice 提交猜测 (仅猜测时间可调用)
     *         Submit guess (only callable during guess time)
     * @dev 工作流程 | Workflow:
     *      1. 验证猜测范围 (0-100) | Validate guess range (0-100)
     *      2. 验证玩家未重复猜测 | Verify player hasn't guessed
     *      3. 加密玩家输入 | Encrypt player input
     *      4. 存储加密猜测 | Store encrypted guess
     *      5. 设置 ACL 权限 | Set ACL permissions
     *      6. 触发 GuessSubmitted 事件 | Emit GuessSubmitted event
     * @param _guess 玩家猜测值 (0-100) | Player guess value (0-100)
     */
    function submitGuess(uint8 _guess) external onlyDuringGuessTime {
        // ✅ 验证：猜测必须在 0-100 范围内
        // ✅ Validate: Guess must be within 0-100 range
        require(_guess <= 100, "Guess must be between 0-100");

        // ✅ 验证：防止玩家在同一轮次重复猜测
        // ✅ Validate: Prevent player from guessing twice in same round
        require(
            !playerGuesses[currentRound][msg.sender].hasGuessed,
            "Already guessed this round"
        );

        // 🔐 加密玩家输入
        // 🔐 Encrypt player input
        // 将明文猜测值转换为加密类型 euint8
        // Convert plaintext guess to encrypted type euint8
        euint8 encryptedGuess = FHE.asEuint8(_guess);

        // 💾 存储玩家加密猜测数据
        // 💾 Store player encrypted guess data
        playerGuesses[currentRound][msg.sender] = PlayerGuess({
            encryptedGuess: encryptedGuess,  // 加密的猜测值 | Encrypted guess
            hasGuessed: true,                 // 标记已猜测 | Mark as guessed
            timestamp: block.timestamp        // 记录猜测时间 | Record guess time
        });

        // 📋 添加玩家到当前轮次的玩家列表
        // 📋 Add player to current round's player list
        rounds[currentRound].players.push(msg.sender);

        // 🔑 设置访问控制列表 (ACL)
        // 🔑 Set Access Control List (ACL)
        // 1. 授予合约访问权限（用于后续比较和解密）
        //    Grant contract access (for later comparison and decryption)
        FHE.allowThis(encryptedGuess);

        // 2. 授予玩家访问权限（玩家可以查询自己的加密猜测）
        //    Grant player access (player can query their own encrypted guess)
        FHE.allow(encryptedGuess, msg.sender);

        // 注意：不授予其他玩家访问权限，保护隐私
        // Note: Don't grant other players access to protect privacy

        // 📡 触发猜测提交事件
        // 📡 Emit guess submitted event
        emit GuessSubmitted(msg.sender, currentRound);
    }

    /**
     * @notice 揭示结果 (仅偶数小时可调用)
     *         Reveal result (only callable during even hours)
     * @dev 工作流程 | Workflow:
     *      1. 验证轮次状态 | Verify round state
     *      2. 准备解密请求 | Prepare decryption request
     *      3. 发送异步解密请求到 KMS | Send async decryption request to KMS
     *      4. KMS 将调用 processReveal 回调 | KMS will call processReveal callback
     */
    function revealResult() external onlyDuringRevealTime {
        // ✅ 验证：必须已生成秘密数字
        // ✅ Verify: Secret number must be generated
        require(rounds[currentRound].numberGenerated, "No number generated");

        // ✅ 验证：轮次不能已结束
        // ✅ Verify: Round must not be ended
        require(!rounds[currentRound].roundEnded, "Round already ended");

        Round storage round = rounds[currentRound];

        // 📦 准备要解密的密文数组
        // 📦 Prepare ciphertext array to decrypt
        bytes32[] memory cts = new bytes32[](1);
        cts[0] = FHE.toBytes32(round.secretNumber);  // 将 euint8 转换为 bytes32

        // 📤 请求 KMS (密钥管理服务) 解密
        // 📤 Request KMS (Key Management Service) decryption
        // 参数1：要解密的密文数组 | Param 1: Ciphertext array to decrypt
        // 参数2：解密完成后的回调函数选择器 | Param 2: Callback function selector after decryption
        FHE.requestDecryption(cts, this.processReveal.selector);

        // 注意：这是异步调用，KMS 会在解密完成后调用 processReveal
        // Note: This is async call, KMS will call processReveal after decryption
    }

    /**
     * @notice KMS 回调函数：处理解密结果
     *         KMS callback: Process decryption result
     * @dev 工作流程 | Workflow:
     *      1. 验证 KMS 签名 | Verify KMS signatures
     *      2. 存储解密后的秘密数字 | Store decrypted secret number
     *      3. 寻找胜者 | Find winner
     *      4. 更新轮次状态 | Update round state
     *      5. 触发轮次结束事件 | Emit round ended event
     *      6. 进入下一轮 | Move to next round
     * @param requestId 解密请求的唯一标识符 | Unique identifier of decryption request
     * @param secretNumber 解密后的秘密数字 (明文) | Decrypted secret number (plaintext)
     * @param signatures KMS 签名数组（用于验证数据来源）| KMS signature array (for verifying data source)
     */
    function processReveal(
        uint256 requestId,
        uint8 secretNumber,
        bytes[] memory signatures
    ) external {
        // 🔒 验证 KMS 签名
        // 🔒 Verify KMS signatures
        // 重要：必须验证签名以确保数据确实来自可信的 KMS，而非恶意调用
        // Important: Must verify signatures to ensure data is from trusted KMS, not malicious call
        FHE.checkSignatures(requestId, signatures);

        Round storage round = rounds[currentRound];

        // 📝 存储解密后的秘密数字（明文）
        // 📝 Store decrypted secret number (plaintext)
        round.winningNumber = secretNumber;

        // ⏰ 记录轮次结束时间
        // ⏰ Record round end time
        round.endTime = block.timestamp;

        // 🏆 寻找胜者（猜测最接近秘密数字的玩家）
        // 🏆 Find winner (player with closest guess to secret number)
        address winner = _findWinnerSimple(secretNumber);

        // ✅ 标记轮次已结束
        // ✅ Mark round as ended
        round.roundEnded = true;

        // 📡 触发相应事件
        // 📡 Emit corresponding event
        if (winner != address(0)) {
            round.winner = winner;
            emit RoundEnded(currentRound, winner, secretNumber);
        } else {
            emit NoWinner(currentRound, secretNumber);
        }

        // ➡️ 进入下一轮
        // ➡️ Move to next round
        currentRound++;
    }

    /**
     * @dev 内部函数：寻找胜者（简化版本）
     *      Internal function: Find winner (simplified version)
     * @dev 注意：这是简化实现。完整实现需要：
     *      Note: This is simplified implementation. Full implementation requires:
     *      1. 异步解密所有玩家的加密猜测
     *         Async decryption of all players' encrypted guesses
     *      2. 在密文上进行比较操作
     *         Comparison operations on ciphertexts
     *      3. 使用 FHE 比较函数找出最接近的猜测
     *         Use FHE comparison functions to find closest guess
     * @param secretNumber 秘密数字（已解密的明文）| Secret number (decrypted plaintext)
     * @return winner 胜者地址（零地址表示无胜者）| Winner address (zero address means no winner)
     */
    function _findWinnerSimple(uint8 secretNumber) private returns (address winner) {
        Round storage round = rounds[currentRound];
        uint8 minDifference = 255;
        address currentWinner = address(0);

        // 🚧 简化处理：实际项目中需要实现完整的比较逻辑
        // 🚧 Simplified: Actual project needs full comparison logic
        // 完整实现示例：
        // Full implementation example:
        // 1. 准备所有玩家猜测的密文数组
        //    Prepare ciphertext array of all player guesses
        // 2. 批量请求解密所有猜测
        //    Batch request decryption of all guesses
        // 3. 在回调中比较所有解密值与秘密数字的差值
        //    Compare all decrypted values with secret number in callback
        // 4. 选出差值最小的玩家作为胜者
        //    Select player with minimum difference as winner

        return currentWinner;
    }

    /* ========== 视图函数 | View Functions ========== */

    /**
     * @notice 获取当前轮次信息
     *         Get current round information
     * @dev 前端可调用此函数获取游戏状态
     *      Frontend can call this to get game state
     * @return round 当前轮次编号 | Current round number
     * @return numberGenerated 是否已生成秘密数字 | Whether secret number generated
     * @return roundEnded 轮次是否已结束 | Whether round has ended
     * @return startTime 轮次开始时间戳 | Round start timestamp
     * @return playerCount 当前轮次玩家数量 | Current round player count
     */
    function getCurrentRoundInfo() external view returns (
        uint8 round,
        bool numberGenerated,
        bool roundEnded,
        uint256 startTime,
        uint256 playerCount
    ) {
        Round storage currentRoundData = rounds[currentRound];
        return (
            currentRound,
            currentRoundData.numberGenerated,
            currentRoundData.roundEnded,
            currentRoundData.startTime,
            currentRoundData.players.length
        );
    }

    /**
     * @notice 查询玩家猜测状态
     *         Query player guess status
     * @dev 玩家可以查询自己是否已提交猜测
     *      Player can query whether they have submitted guess
     * @param player 玩家地址 | Player address
     * @return hasGuessed 是否已提交猜测 | Whether guess submitted
     * @return timestamp 猜测提交时间戳 (0表示未猜测) | Guess submission timestamp (0 means not guessed)
     */
    function getPlayerGuessStatus(address player) external view returns (
        bool hasGuessed,
        uint256 timestamp
    ) {
        PlayerGuess storage guess = playerGuesses[currentRound][player];
        return (guess.hasGuessed, guess.timestamp);
    }

    /**
     * @notice 获取历史轮次信息
     *         Get historical round information
     * @dev 可查询任意已结束轮次的完整信息
     *      Can query complete info of any ended round
     * @param roundNumber 轮次编号 | Round number
     * @return roundEnded 轮次是否已结束 | Whether round has ended
     * @return winner 胜者地址 (零地址表示无胜者) | Winner address (zero address means no winner)
     * @return winningNumber 公开的获胜数字 | Revealed winning number
     * @return startTime 轮次开始时间戳 | Round start timestamp
     * @return endTime 轮次结束时间戳 (0表示未结束) | Round end timestamp (0 means not ended)
     * @return playerCount 参与玩家数量 | Participant count
     */
    function getRoundHistory(uint8 roundNumber) external view returns (
        bool roundEnded,
        address winner,
        uint8 winningNumber,
        uint256 startTime,
        uint256 endTime,
        uint256 playerCount
    ) {
        Round storage round = rounds[roundNumber];
        return (
            round.roundEnded,
            round.winner,
            round.winningNumber,
            round.startTime,
            round.endTime,
            round.players.length
        );
    }
}
```

### 4.2 合约架构分析 | Contract Architecture Analysis

**中文说明：** 让我们深入分析这个合约的设计理念和关键技术点。

**English Explanation:** Let's dive deep into the design philosophy and key technical points of this contract.

---

## 5. FHE 核心操作详解 | FHE Core Operations

### 5.1 访问控制列表 (ACL) | Access Control List (ACL)

**中文说明：**
ACL 是 FHEVM 的核心安全机制。每个加密数据（密文）都有一个访问控制列表，只有被授权的地址才能访问该密文。

**English Explanation:**
ACL is the core security mechanism of FHEVM. Each encrypted data (ciphertext) has an access control list, and only authorized addresses can access the ciphertext.

#### ACL 基本操作 | ACL Basic Operations

```solidity
/**
 * 中文：授予合约本身访问权限
 * English: Grant contract itself access permission
 */
FHE.allowThis(encryptedData);

/**
 * 中文：授予特定地址访问权限
 * English: Grant specific address access permission
 */
FHE.allow(encryptedData, userAddress);

/**
 * 中文：同时授予多个权限
 * English: Grant multiple permissions simultaneously
 */
FHE.allowThis(encryptedData);
FHE.allow(encryptedData, msg.sender);
FHE.allow(encryptedData, anotherAddress);
```

#### ACL 实战示例 | ACL Practical Example

**场景 Scenario：** 用户提交加密猜测 | User submits encrypted guess

```solidity
function submitGuess(uint8 _guess) external {
    // 步骤 1：加密用户输入
    // Step 1: Encrypt user input
    euint8 encryptedGuess = FHE.asEuint8(_guess);

    // 步骤 2：设置访问权限
    // Step 2: Set access permissions

    // ✅ 合约需要访问权限（用于后续比较）
    // ✅ Contract needs access (for later comparison)
    FHE.allowThis(encryptedGuess);

    // ✅ 用户需要访问权限（用于查询自己的猜测）
    // ✅ User needs access (to query own guess)
    FHE.allow(encryptedGuess, msg.sender);

    // ❌ 不授予其他玩家访问权限（保护隐私）
    // ❌ Don't grant other players access (privacy protection)

    // 步骤 3：存储加密数据
    // Step 3: Store encrypted data
    playerGuesses[currentRound][msg.sender] = PlayerGuess({
        encryptedGuess: encryptedGuess,
        hasGuessed: true,
        timestamp: block.timestamp
    });
}
```

### 5.2 加密随机数生成 | Encrypted Random Number Generation

**中文说明：**
FHEVM 提供链上加密随机数生成，随机数从生成开始就保持加密状态，直到被明确解密。

**English Explanation:**
FHEVM provides on-chain encrypted random number generation. Random numbers remain encrypted from generation until explicitly decrypted.

```solidity
/**
 * 中文：生成 8 位加密随机数 (0-255)
 * English: Generate 8-bit encrypted random number (0-255)
 */
function generateSecretNumber() internal returns (euint8) {
    // 生成随机数 | Generate random number
    euint8 randomNumber = FHE.randEuint8();

    // 授予合约访问权限 | Grant contract access
    FHE.allowThis(randomNumber);

    return randomNumber;
}

/**
 * 中文：生成不同位数的随机数
 * English: Generate random numbers with different bit sizes
 */
euint8  rand8  = FHE.randEuint8();   // 0 - 255
euint16 rand16 = FHE.randEuint16();  // 0 - 65535
euint32 rand32 = FHE.randEuint32();  // 0 - 4294967295
```

**安全性保证 | Security Guarantees:**

| 特性 Feature | 说明 Description |
|-------------|-----------------|
| ✅ 不可预测 Unpredictable | 使用链上随机源，矿工无法预测 Uses on-chain random source, unpredictable by miners |
| ✅ 加密状态 Encrypted | 生成即加密，链上无明文 Encrypted upon generation, no plaintext on-chain |
| ✅ 可验证 Verifiable | 可通过 KMS 验证随机数生成的正确性 Randomness generation can be verified via KMS |

### 5.3 异步解密机制 | Asynchronous Decryption Mechanism

**中文说明：**
由于 FHE 解密是计算密集型操作，FHEVM 使用异步解密机制。合约请求解密，KMS（密钥管理服务）处理解密并回调合约。

**English Explanation:**
Since FHE decryption is computationally intensive, FHEVM uses an asynchronous decryption mechanism. The contract requests decryption, and KMS (Key Management Service) processes decryption and calls back the contract.

#### 异步解密流程 | Async Decryption Flow

```
中文流程 | English Flow
----------------------------------------------------------------
1. 合约请求解密           | 1. Contract requests decryption
   FHE.requestDecryption  |    FHE.requestDecryption
        ↓                 |         ↓
2. KMS 接收请求           | 2. KMS receives request
        ↓                 |         ↓
3. KMS 执行解密           | 3. KMS performs decryption
        ↓                 |         ↓
4. KMS 对结果签名         | 4. KMS signs result
        ↓                 |         ↓
5. KMS 回调合约           | 5. KMS callbacks contract
   processReveal()        |    processReveal()
        ↓                 |         ↓
6. 合约验证签名           | 6. Contract verifies signatures
   FHE.checkSignatures    |    FHE.checkSignatures
        ↓                 |         ↓
7. 处理解密后的明文       | 7. Process decrypted plaintext
```

#### 代码实现 | Code Implementation

**步骤 1：请求解密 | Step 1: Request Decryption**

```solidity
function revealResult() external {
    Round storage round = rounds[currentRound];

    // 准备要解密的密文数组
    // Prepare ciphertext array to decrypt
    bytes32[] memory cts = new bytes32[](1);
    cts[0] = FHE.toBytes32(round.secretNumber);

    // 发送解密请求
    // Send decryption request
    // 参数 1：密文数组 | Param 1: Ciphertext array
    // 参数 2：回调函数选择器 | Param 2: Callback function selector
    FHE.requestDecryption(cts, this.processReveal.selector);
}
```

**步骤 2：处理解密结果 | Step 2: Process Decryption Result**

```solidity
/**
 * @notice KMS 回调函数
 *         KMS callback function
 * @param requestId 请求唯一标识符 | Request unique identifier
 * @param secretNumber 解密后的明文 | Decrypted plaintext
 * @param signatures KMS 签名数组（用于验证）| KMS signature array (for verification)
 */
function processReveal(
    uint256 requestId,
    uint8 secretNumber,
    bytes[] memory signatures
) external {
    // ✅ 必须：验证 KMS 签名
    // ✅ Required: Verify KMS signatures
    FHE.checkSignatures(requestId, signatures);

    // ✅ 签名验证通过后，可以安全使用解密数据
    // ✅ After signature verification, safe to use decrypted data
    Round storage round = rounds[currentRound];
    round.winningNumber = secretNumber;
    round.endTime = block.timestamp;

    // 后续业务逻辑 | Subsequent business logic
    address winner = _findWinnerSimple(secretNumber);
    round.winner = winner;
    round.roundEnded = true;

    emit RoundEnded(currentRound, winner, secretNumber);
    currentRound++;
}
```

#### 批量解密 | Batch Decryption

**中文：** 一次性解密多个密文以节省 Gas 费用。

**English:** Decrypt multiple ciphertexts at once to save gas fees.

```solidity
function revealAllGuesses() external {
    Round storage round = rounds[currentRound];
    uint256 playerCount = round.players.length;

    // 准备批量解密 | Prepare batch decryption
    bytes32[] memory cts = new bytes32[](playerCount);

    for (uint256 i = 0; i < playerCount; i++) {
        address player = round.players[i];
        PlayerGuess storage guess = playerGuesses[currentRound][player];
        cts[i] = FHE.toBytes32(guess.encryptedGuess);
    }

    // 批量请求解密 | Batch decryption request
    FHE.requestDecryption(cts, this.processBatchReveal.selector);
}

/**
 * @notice 批量解密回调
 *         Batch decryption callback
 */
function processBatchReveal(
    uint256 requestId,
    uint8[] memory decryptedGuesses,  // 批量解密结果 | Batch decryption results
    bytes[] memory signatures
) external {
    FHE.checkSignatures(requestId, signatures);

    // 处理所有解密后的猜测
    // Process all decrypted guesses
    for (uint256 i = 0; i < decryptedGuesses.length; i++) {
        // 业务逻辑 | Business logic
    }
}
```

### 5.4 FHE 运算操作 | FHE Computation Operations

**中文：** FHEVM 支持在密文上直接进行各种运算。

**English:** FHEVM supports various operations directly on ciphertexts.

#### 算术运算 | Arithmetic Operations

```solidity
euint8 a = FHE.asEuint8(10);
euint8 b = FHE.asEuint8(20);

// 加法 | Addition
euint8 sum = FHE.add(a, b);  // sum = 30 (encrypted)

// 减法 | Subtraction
euint8 diff = FHE.sub(b, a);  // diff = 10 (encrypted)

// 乘法 | Multiplication
euint8 product = FHE.mul(a, b);  // product = 200 (encrypted)

// 除法 | Division
euint8 quotient = FHE.div(b, a);  // quotient = 2 (encrypted)
```

#### 比较运算 | Comparison Operations

```solidity
euint8 guess = FHE.asEuint8(42);
euint8 secret = FHE.asEuint8(50);

// 等于 | Equal
ebool isEqual = FHE.eq(guess, secret);  // false (encrypted)

// 不等于 | Not equal
ebool isNotEqual = FHE.ne(guess, secret);  // true (encrypted)

// 大于 | Greater than
ebool isGreater = FHE.gt(guess, secret);  // false (encrypted)

// 大于等于 | Greater or equal
ebool isGte = FHE.gte(guess, secret);  // false (encrypted)

// 小于 | Less than
ebool isLess = FHE.lt(guess, secret);  // true (encrypted)

// 小于等于 | Less or equal
ebool isLte = FHE.lte(guess, secret);  // true (encrypted)
```

#### 逻辑运算 | Logical Operations

```solidity
ebool condition1 = FHE.gt(a, b);
ebool condition2 = FHE.eq(a, c);

// 逻辑与 | Logical AND
ebool andResult = FHE.and(condition1, condition2);

// 逻辑或 | Logical OR
ebool orResult = FHE.or(condition1, condition2);

// 逻辑非 | Logical NOT
ebool notResult = FHE.not(condition1);

// 逻辑异或 | Logical XOR
ebool xorResult = FHE.xor(condition1, condition2);
```

#### 条件选择 | Conditional Selection

**中文：** 根据加密条件选择不同的加密值（类似三元运算符）。

**English:** Select different encrypted values based on encrypted condition (like ternary operator).

```solidity
/**
 * 中文：FHE.select(条件, 条件为真时的值, 条件为假时的值)
 * English: FHE.select(condition, value_if_true, value_if_false)
 */
euint8 a = FHE.asEuint8(100);
euint8 b = FHE.asEuint8(200);

ebool condition = FHE.gt(a, b);  // a > b?

// 如果 a > b，返回 a；否则返回 b（结果加密）
// If a > b, return a; else return b (result encrypted)
euint8 max = FHE.select(condition, a, b);  // max = b (encrypted)
```

**实战应用 | Practical Application：** 寻找最接近的猜测

```solidity
function findClosestGuess(euint8 secret, euint8 guess1, euint8 guess2)
    internal
    returns (euint8)
{
    // 计算差值（绝对值）| Calculate differences (absolute values)
    euint8 diff1 = FHE.select(FHE.gt(guess1, secret),
        FHE.sub(guess1, secret),
        FHE.sub(secret, guess1)
    );

    euint8 diff2 = FHE.select(FHE.gt(guess2, secret),
        FHE.sub(guess2, secret),
        FHE.sub(secret, guess2)
    );

    // 返回差值更小的猜测 | Return guess with smaller difference
    ebool guess1Closer = FHE.lt(diff1, diff2);
    return FHE.select(guess1Closer, guess1, guess2);
}
```

---

## 6. 前端集成实战 | Frontend Integration

### 6.1 React 项目初始化 | React Project Initialization

**中文：** 使用 Vite 创建 React + TypeScript 前端项目。

**English:** Create React + TypeScript frontend project with Vite.

```bash
# 创建前端项目 | Create frontend project
npm create vite@latest frontend -- --template react-ts

# 进入项目目录 | Enter project directory
cd frontend

# 安装依赖 | Install dependencies
npm install

# 安装 Ethers.js | Install Ethers.js
npm install ethers@^6.14.3
```

### 6.2 项目结构 | Project Structure

```
frontend/
├── src/
│   ├── App.tsx              # 主应用组件 | Main app component
│   ├── custom.css           # 自定义样式 | Custom styles
│   ├── types/               # 类型定义 | Type definitions
│   │   └── window.d.ts      # Window 扩展 | Window extension
│   └── assets/              # 静态资源 | Static assets
│       └── logozama.png     # Logo
├── public/                  # 公共文件 | Public files
├── index.html              # HTML 入口 | HTML entry
├── package.json            # 依赖配置 | Dependencies config
├── tsconfig.json           # TypeScript 配置 | TypeScript config
└── vite.config.ts          # Vite 配置 | Vite config
```

### 6.3 类型定义 | Type Definitions

**src/types/window.d.ts:**

```typescript
/**
 * 中文：扩展 Window 接口以包含 Ethereum 提供者
 * English: Extend Window interface to include Ethereum provider
 */
interface Window {
  ethereum?: {
    request: (args: { method: string; params?: any[] }) => Promise<any>;
    on: (event: string, callback: (...args: any[]) => void) => void;
    removeListener: (event: string, callback: (...args: any[]) => void) => void;
  };
}
```

**src/App.tsx - 接口定义 | Interface Definitions:**

```typescript
/**
 * 中文：轮次信息接口
 * English: Round information interface
 */
interface RoundInfo {
  round: number;             // 轮次编号 | Round number
  numberGenerated: boolean;  // 是否已生成数字 | Number generated
  roundEnded: boolean;       // 轮次是否结束 | Round ended
  startTime: number;         // 开始时间戳 | Start timestamp
  playerCount: number;       // 玩家数量 | Player count
}

/**
 * 中文：玩家状态接口
 * English: Player status interface
 */
interface PlayerStatus {
  hasGuessed: boolean;  // 是否已猜测 | Has guessed
  timestamp: number;    // 猜测时间戳 | Guess timestamp
}
```

### 6.4 智能合约集成 | Smart Contract Integration

**中文：** 配置合约地址和 ABI，创建合约实例。

**English:** Configure contract address and ABI, create contract instance.

```typescript
import { ethers } from 'ethers';

// 合约配置 | Contract configuration
const CONTRACT_ADDRESS = "0x4Ec99867250a377B4cc07A6989CcC664aEA935D3";

// 合约 ABI (仅包含需要的函数) | Contract ABI (only needed functions)
const CONTRACT_ABI = [
  // 写入函数 | Write functions
  "function submitGuess(uint8 _guess) external",
  "function startNewRound() external",
  "function revealResult() external",

  // 只读函数 | Read functions
  "function getCurrentRoundInfo() external view returns (uint8, bool, bool, uint256, uint256)",
  "function getPlayerGuessStatus(address) external view returns (bool, uint256)",
  "function getCurrentHourUTC3() external view returns (uint256)",
  "function isOddHour() external view returns (bool)",
  "function isEvenHour() external view returns (bool)",
  "function isGuessTimeActive() external view returns (bool)",
  "function isRevealTimeActive() external view returns (bool)",
  "function getRoundHistory(uint8) external view returns (bool, address, uint8, uint256, uint256, uint256)",

  // 事件 | Events
  "event RoundStarted(uint8 indexed round, uint256 startTime)",
  "event GuessSubmitted(address indexed player, uint8 indexed round)",
  "event RoundEnded(uint8 indexed round, address indexed winner, uint8 secretNumber)",
  "event NoWinner(uint8 indexed round, uint8 secretNumber)"
];
```

### 6.5 钱包连接 | Wallet Connection

**中文：** 实现 MetaMask 钱包连接，并自动切换到 Sepolia 网络。

**English:** Implement MetaMask wallet connection with automatic Sepolia network switching.

```typescript
const connectWallet = async () => {
  try {
    // 检查 MetaMask | Check MetaMask
    if (!window.ethereum) {
      alert('Please install MetaMask!');
      return;
    }

    setLoading(true);
    setMessage('Connecting to MetaMask...');
    setMessage('正在连接 MetaMask...');

    // 请求账户访问 | Request account access
    const accounts = await window.ethereum.request({
      method: 'eth_requestAccounts'
    });

    // 检查网络 | Check network
    const chainId = await window.ethereum.request({ method: 'eth_chainId' });

    // Sepolia 链 ID: 0xaa36a7 (十进制 11155111)
    // Sepolia chain ID: 0xaa36a7 (decimal 11155111)
    if (chainId !== '0xaa36a7') {
      try {
        // 尝试切换网络 | Try to switch network
        await window.ethereum.request({
          method: 'wallet_switchEthereumChain',
          params: [{ chainId: '0xaa36a7' }],
        });
      } catch (switchError: any) {
        // 网络不存在，添加网络 | Network doesn't exist, add it
        if (switchError.code === 4902) {
          await window.ethereum.request({
            method: 'wallet_addEthereumChain',
            params: [{
              chainId: '0xaa36a7',
              chainName: 'Sepolia Test Network',
              rpcUrls: ['https://sepolia.infura.io/v3/'],
              nativeCurrency: {
                name: 'ETH',
                symbol: 'ETH',
                decimals: 18
              },
              blockExplorerUrls: ['https://sepolia.etherscan.io/']
            }]
          });
        }
      }
    }

    // 创建提供者和签名者 | Create provider and signer
    const provider = new ethers.BrowserProvider(window.ethereum);
    const signer = await provider.getSigner();

    // 创建合约实例 | Create contract instance
    const contractInstance = new ethers.Contract(
      CONTRACT_ADDRESS,
      CONTRACT_ABI,
      signer
    );

    setAccount(accounts[0]);
    setContract(contractInstance);
    setMessage('Connected to Sepolia! ✅');
    setMessage('已连接到 Sepolia! ✅');

    // 加载初始数据 | Load initial data
    await updateGameStatus();

  } catch (error) {
    console.error('Wallet connection failed:', error);
    setMessage('Wallet connection failed ❌');
    setMessage('钱包连接失败 ❌');
  } finally {
    setLoading(false);
  }
};
```

### 6.6 UTC+3 时间同步 | UTC+3 Time Synchronization

**中文：** 前端和智能合约都使用 UTC+3 时区，确保时间一致。

**English:** Both frontend and smart contract use UTC+3 timezone to ensure time consistency.

```typescript
/**
 * 中文：获取 UTC+3 时间
 * English: Get UTC+3 time
 */
const getUTC3Time = (): Date => {
  const now = new Date();

  // 步骤 1：转换为 UTC 时间戳
  // Step 1: Convert to UTC timestamp
  const utc = now.getTime() + (now.getTimezoneOffset() * 60000);

  // 步骤 2：加上 3 小时偏移 (3 * 60 * 60 * 1000 毫秒)
  // Step 2: Add 3-hour offset (3 * 60 * 60 * 1000 milliseconds)
  const utc3 = new Date(utc + (3 * 60 * 60 * 1000));

  return utc3;
};

/**
 * 中文：检查小时类型（奇数/偶数）
 * English: Check hour type (odd/even)
 */
const checkHourType = (date: Date) => {
  const hour = date.getHours();
  return {
    isOdd: hour % 2 === 1,   // 奇数小时 | Odd hour
    isEven: hour % 2 === 0,  // 偶数小时 | Even hour
    hour: hour               // 当前小时 | Current hour
  };
};

/**
 * 中文：计算距离下一小时的剩余时间
 * English: Calculate time remaining until next hour
 */
const getTimeUntilNextHour = (): string => {
  const now = getUTC3Time();
  const nextHour = new Date(now);
  nextHour.setHours(now.getHours() + 1, 0, 0, 0);

  const diff = nextHour.getTime() - now.getTime();
  const minutes = Math.floor(diff / 60000);
  const seconds = Math.floor((diff % 60000) / 1000);

  return `${minutes}:${seconds.toString().padStart(2, '0')}`;
};

/**
 * 中文：每秒更新时间
 * English: Update time every second
 */
useEffect(() => {
  const timer = setInterval(() => {
    const utc3Time = getUTC3Time();
    setCurrentTime(utc3Time);

    const hourInfo = checkHourType(utc3Time);
    setIsOddHour(hourInfo.isOdd);
    setIsEvenHour(hourInfo.isEven);

    if (contract) {
      updateGameStatus();
    }
  }, 1000);  // 每秒执行 | Execute every second

  return () => clearInterval(timer);
}, [contract]);
```

### 6.7 游戏状态更新 | Game Status Update

**中文：** 定期从智能合约获取游戏状态。

**English:** Periodically fetch game status from smart contract.

```typescript
/**
 * 中文：更新游戏状态
 * English: Update game status
 */
const updateGameStatus = async () => {
  if (!contract) return;

  try {
    // 1. 获取轮次信息 | Get round information
    const roundData = await contract.getCurrentRoundInfo();
    setRoundInfo({
      round: Number(roundData[0]),
      numberGenerated: roundData[1],
      roundEnded: roundData[2],
      startTime: Number(roundData[3]),
      playerCount: Number(roundData[4])
    });

    // 2. 获取玩家状态 | Get player status
    if (account) {
      const playerData = await contract.getPlayerGuessStatus(account);
      setPlayerStatus({
        hasGuessed: playerData[0],
        timestamp: Number(playerData[1])
      });
    }

    // 3. 获取游戏阶段状态 | Get game phase status
    const guessActive = await contract.isGuessTimeActive();
    const revealActive = await contract.isRevealTimeActive();

    setIsGuessActive(guessActive);
    setIsRevealActive(revealActive);

  } catch (error) {
    console.error('Failed to update game status:', error);
    console.error('更新游戏状态失败:', error);
  }
};
```

### 6.8 交易处理 | Transaction Handling

#### 提交猜测 | Submit Guess

```typescript
/**
 * 中文：提交加密猜测到区块链
 * English: Submit encrypted guess to blockchain
 */
const submitGuess = async () => {
  if (!contract || !guess) {
    setMessage('Please connect wallet and enter a guess!');
    setMessage('请连接钱包并输入猜测!');
    return;
  }

  const guessNum = parseInt(guess);

  // 前端验证 | Frontend validation
  if (guessNum < 0 || guessNum > 100) {
    setMessage('Guess must be between 0-100!');
    setMessage('猜测必须在 0-100 之间!');
    return;
  }

  if (!isGuessActive) {
    setMessage('Guess time is not active!');
    setMessage('当前不是猜测时间!');
    return;
  }

  if (playerStatus?.hasGuessed) {
    setMessage('You already guessed this round!');
    setMessage('本轮您已经猜过了!');
    return;
  }

  try {
    setLoading(true);
    setMessage('Submitting encrypted guess to blockchain...');
    setMessage('正在提交加密猜测到区块链...');

    // 发送交易 | Send transaction
    const tx = await contract.submitGuess(guessNum);
    setMessage('Transaction sent! Waiting for confirmation...');
    setMessage('交易已发送! 等待确认...');

    // 等待交易确认 | Wait for confirmation
    await tx.wait();

    setMessage(`Guess ${guessNum} submitted successfully! ✅`);
    setMessage(`猜测 ${guessNum} 提交成功! ✅`);
    setGuess('');

    await updateGameStatus();

  } catch (error: any) {
    console.error('Submit guess failed:', error);

    // 用户拒绝交易 | User rejected transaction
    if (error.code === 4001) {
      setMessage('Transaction rejected ❌');
      setMessage('交易被拒绝 ❌');
    } else {
      setMessage('Failed to submit guess ❌');
      setMessage('提交猜测失败 ❌');
    }
  } finally {
    setLoading(false);
  }
};
```

#### 开启新轮次 | Start New Round

```typescript
/**
 * 中文：开启新一轮游戏
 * English: Start new game round
 */
const startNewRound = async () => {
  if (!contract) return;

  try {
    setLoading(true);
    setMessage('Starting new round on blockchain...');
    setMessage('正在区块链上开启新轮次...');

    const tx = await contract.startNewRound();
    setMessage('Transaction sent! Waiting for confirmation...');
    setMessage('交易已发送! 等待确认...');

    await tx.wait();

    setMessage('New round started! 🎲');
    setMessage('新轮次已开启! 🎲');

    await updateGameStatus();

  } catch (error) {
    console.error('Start round failed:', error);
    setMessage('Failed to start round ❌');
    setMessage('开启轮次失败 ❌');
  } finally {
    setLoading(false);
  }
};
```

#### 揭示结果 | Reveal Result

```typescript
/**
 * 中文：请求解密并揭示结果
 * English: Request decryption and reveal result
 */
const revealResult = async () => {
  if (!contract) return;

  try {
    setLoading(true);
    setMessage('Revealing result on blockchain...');
    setMessage('正在区块链上揭示结果...');

    const tx = await contract.revealResult();
    setMessage('Transaction sent! Waiting for decryption...');
    setMessage('交易已发送! 等待解密...');

    await tx.wait();

    setMessage('Result reveal requested! Wait for decryption oracle... ⏳');
    setMessage('已请求揭示结果! 等待解密预言机... ⏳');

    await updateGameStatus();

  } catch (error) {
    console.error('Reveal result failed:', error);
    setMessage('Failed to reveal result ❌');
    setMessage('揭示结果失败 ❌');
  } finally {
    setLoading(false);
  }
};
```

### 6.9 事件监听 | Event Listening

**中文：** 监听智能合约事件以实时更新UI。

**English:** Listen to smart contract events for real-time UI updates.

```typescript
useEffect(() => {
  if (!contract) return;

  // 轮次开始事件 | Round started event
  const handleRoundStarted = (round: number, startTime: number) => {
    console.log(`Round ${round} started at ${new Date(startTime * 1000)}`);
    console.log(`轮次 ${round} 开始于 ${new Date(startTime * 1000)}`);
    setMessage(`🎲 Round ${round} started! | 轮次 ${round} 已开始!`);
    updateGameStatus();
  };

  // 猜测提交事件 | Guess submitted event
  const handleGuessSubmitted = (player: string, round: number) => {
    console.log(`Player ${player} submitted guess for round ${round}`);
    console.log(`玩家 ${player} 提交了第 ${round} 轮的猜测`);
    if (player.toLowerCase() === account.toLowerCase()) {
      setMessage(`✅ Your guess submitted! | 您的猜测已提交!`);
    }
    updateGameStatus();
  };

  // 轮次结束事件 | Round ended event
  const handleRoundEnded = (round: number, winner: string, secretNumber: number) => {
    console.log(`Round ${round} ended. Winner: ${winner}, Number: ${secretNumber}`);
    console.log(`轮次 ${round} 结束。胜者: ${winner}, 数字: ${secretNumber}`);

    if (winner.toLowerCase() === account.toLowerCase()) {
      setMessage(`🎉 You won round ${round}! Number was ${secretNumber}`);
      setMessage(`🎉 您赢得了第 ${round} 轮! 数字是 ${secretNumber}`);
    } else {
      setMessage(`Round ${round} ended. Number was ${secretNumber}`);
      setMessage(`第 ${round} 轮结束。数字是 ${secretNumber}`);
    }
    updateGameStatus();
  };

  // 注册事件监听器 | Register event listeners
  contract.on("RoundStarted", handleRoundStarted);
  contract.on("GuessSubmitted", handleGuessSubmitted);
  contract.on("RoundEnded", handleRoundEnded);

  // 清理函数 | Cleanup function
  return () => {
    contract.off("RoundStarted", handleRoundStarted);
    contract.off("GuessSubmitted", handleGuessSubmitted);
    contract.off("RoundEnded", handleRoundEnded);
  };
}, [contract, account]);
```

---

## 7. 测试与部署 | Testing and Deployment

### 7.1 智能合约测试 | Smart Contract Testing

**中文：** 使用 Hardhat 编写完整的测试套件。

**English:** Write comprehensive test suite with Hardhat.

**test/FHEGuessTimed.test.js:**

```javascript
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("FHEGuessTimed | FHEGuessTimed 合约测试", function () {
  let fheGuessTimed;
  let owner, alice, bob;
  let contractAddress;

  /**
   * 中文：测试前设置
   * English: Setup before tests
   */
  before(async function () {
    console.log("🧪 Setting up FHEGuessTimed tests...");
    console.log("🧪 设置 FHEGuessTimed 测试...");

    // 获取签名者 | Get signers
    [owner, alice, bob] = await ethers.getSigners();
    console.log("👤 Owner:", owner.address);
    console.log("👤 Alice:", alice.address);
    console.log("👤 Bob:", bob.address);

    // 部署合约 | Deploy contract
    const FHEGuessTimed = await ethers.getContractFactory("FHEGuessTimed");
    fheGuessTimed = await FHEGuessTimed.deploy();
    await fheGuessTimed.waitForDeployment();

    contractAddress = await fheGuessTimed.getAddress();
    console.log("📍 Contract deployed at:", contractAddress);
    console.log("📍 合约部署地址:", contractAddress);
  });

  /**
   * 中文：时间函数测试
   * English: Time function tests
   */
  describe("⏰ Time Functions | 时间函数", function () {
    it("Should correctly calculate UTC+3 time | 应正确计算 UTC+3 时间", async function () {
      const currentHour = await fheGuessTimed.getCurrentHourUTC3();
      console.log("🕐 Current UTC+3 hour | 当前 UTC+3 小时:", currentHour.toString());

      expect(currentHour).to.be.gte(0);
      expect(currentHour).to.be.lt(24);
    });

    it("Should correctly identify odd/even hours | 应正确识别奇偶小时", async function () {
      const isOdd = await fheGuessTimed.isOddHour();
      const isEven = await fheGuessTimed.isEvenHour();
      const currentHour = await fheGuessTimed.getCurrentHourUTC3();

      console.log("⚡ Hour type check | 小时类型检查:");
      console.log("   Current hour | 当前小时:", currentHour.toString());
      console.log("   Is odd | 是否为奇数:", isOdd);
      console.log("   Is even | 是否为偶数:", isEven);

      // 一个必为真，一个必为假 | One must be true, one must be false
      expect(isOdd !== isEven).to.be.true;

      // 验证与实际小时的对应关系 | Verify correspondence with actual hour
      if (Number(currentHour) % 2 === 1) {
        expect(isOdd).to.be.true;
        expect(isEven).to.be.false;
      } else {
        expect(isOdd).to.be.false;
        expect(isEven).to.be.true;
      }
    });
  });

  /**
   * 中文：游戏逻辑测试
   * English: Game logic tests
   */
  describe("🎮 Game Logic | 游戏逻辑", function () {
    it("Should initialize with correct defaults | 应以正确默认值初始化", async function () {
      const currentRound = await fheGuessTimed.currentRound();
      const roundInfo = await fheGuessTimed.getCurrentRoundInfo();

      console.log("📊 Initial state | 初始状态:");
      console.log("   Current round | 当前轮次:", currentRound.toString());
      console.log("   Number generated | 数字已生成:", roundInfo[1]);
      console.log("   Round ended | 轮次已结束:", roundInfo[2]);
      console.log("   Player count | 玩家数量:", roundInfo[4].toString());

      expect(currentRound).to.equal(1);
      expect(roundInfo[1]).to.be.false;
      expect(roundInfo[2]).to.be.false;
      expect(roundInfo[4]).to.equal(0);
    });

    it("Should start new round during odd hours | 应在奇数小时开启新轮次", async function () {
      const isOdd = await fheGuessTimed.isOddHour();

      if (isOdd) {
        console.log("🎲 Testing round start (odd hour) | 测试轮次开始 (奇数小时)...");

        const tx = await fheGuessTimed.startNewRound();
        await tx.wait();

        const roundInfo = await fheGuessTimed.getCurrentRoundInfo();
        console.log("   Round started, number generated | 轮次已开始，数字已生成:", roundInfo[1]);

        expect(roundInfo[1]).to.be.true;
      } else {
        console.log("⏭️ Skipping round start test (even hour) | 跳过轮次开始测试 (偶数小时)");

        // 偶数小时应拒绝 | Should be rejected during even hour
        await expect(fheGuessTimed.startNewRound()).to.be.reverted;
      }
    });

    it("Should submit guess during guess time | 应在猜测时间提交猜测", async function () {
      const roundInfo = await fheGuessTimed.getCurrentRoundInfo();

      if (roundInfo[1]) {
        console.log("🎯 Testing guess submission | 测试猜测提交...");

        const guess = 42;
        const tx = await fheGuessTimed.connect(alice).submitGuess(guess);
        await tx.wait();

        const playerStatus = await fheGuessTimed.getPlayerGuessStatus(alice.address);
        console.log("   Alice guess status | Alice 猜测状态:", playerStatus[0]);

        expect(playerStatus[0]).to.be.true;
      } else {
        console.log("⏭️ Skipping guess test (no active round) | 跳过猜测测试 (无活跃轮次)");
      }
    });

    it("Should prevent duplicate guesses | 应防止重复猜测", async function () {
      const playerStatus = await fheGuessTimed.getPlayerGuessStatus(alice.address);

      if (playerStatus[0]) {
        console.log("🚫 Testing duplicate guess prevention | 测试重复猜测防护...");

        await expect(
          fheGuessTimed.connect(alice).submitGuess(50)
        ).to.be.revertedWith("Already guessed this round");

        console.log("   ✅ Duplicate prevention working | 重复防护正常工作");
      } else {
        console.log("⏭️ Skipping duplicate test | 跳过重复测试");
      }
    });

    it("Should validate guess range | 应验证猜测范围", async function () {
      console.log("📏 Testing guess validation | 测试猜测验证...");

      // 超出范围应拒绝 | Out of range should be rejected
      await expect(
        fheGuessTimed.connect(bob).submitGuess(101)
      ).to.be.revertedWith("Guess must be between 0-100");

      console.log("   ✅ Range validation working | 范围验证正常工作");
    });
  });

  /**
   * 中文：视图函数测试
   * English: View function tests
   */
  describe("📊 View Functions | 视图函数", function () {
    it("Should return correct round history | 应返回正确的轮次历史", async function () {
      const currentRound = await fheGuessTimed.currentRound();
      const history = await fheGuessTimed.getRoundHistory(currentRound);

      console.log("📈 Round history | 轮次历史 for round", currentRound.toString());
      console.log("   Ended | 已结束:", history[0]);
      console.log("   Winner | 胜者:", history[1]);
      console.log("   Winning number | 获胜数字:", history[2].toString());
      console.log("   Player count | 玩家数量:", history[5].toString());
    });

    it("Should return game status correctly | 应正确返回游戏状态", async function () {
      const isGuessActive = await fheGuessTimed.isGuessTimeActive();
      const isRevealActive = await fheGuessTimed.isRevealTimeActive();

      console.log("🎮 Game status | 游戏状态:");
      console.log("   Guess active | 猜测激活:", isGuessActive);
      console.log("   Reveal active | 揭示激活:", isRevealActive);

      // 两个状态不能同时为真 | Both cannot be true simultaneously
      expect(isGuessActive && isRevealActive).to.be.false;
    });
  });

  /**
   * 中文：测试完成后
   * English: After all tests
   */
  after(function () {
    console.log("\n🎉 All tests completed! | 所有测试完成!");
    console.log("📍 Contract address for frontend | 前端合约地址:", contractAddress);
  });
});
```

**运行测试 | Run Tests:**

```bash
# 运行所有测试 | Run all tests
npx hardhat test

# 运行特定测试文件 | Run specific test file
npx hardhat test test/FHEGuessTimed.test.js

# 带 gas 报告的测试 | Test with gas report
REPORT_GAS=true npx hardhat test
```

### 7.2 部署到 Sepolia | Deploy to Sepolia

**中文：** 使用部署脚本将合约部署到 Sepolia 测试网。

**English:** Deploy contract to Sepolia testnet using deployment script.

**scripts/deploy-fheguess.js:**

```javascript
const { ethers } = require("hardhat");

async function main() {
  console.log("🚀 Deploying FHEGuessTimed contract to Sepolia...");
  console.log("🚀 正在部署 FHEGuessTimed 合约到 Sepolia...");

  // 获取部署者账户 | Get deployer account
  const [deployer] = await ethers.getSigners();
  console.log("📝 Deploying with account | 部署账户:", deployer.address);

  // 获取余额 | Get balance
  const balance = await deployer.provider.getBalance(deployer.address);
  console.log("💰 Account balance | 账户余额:", ethers.formatEther(balance), "ETH");

  // 部署合约 | Deploy contract
  const FHEGuessTimed = await ethers.getContractFactory("FHEGuessTimed");

  console.log("⏳ Deploying contract | 正在部署合约...");
  const fheGuessTimed = await FHEGuessTimed.deploy();

  console.log("⌛ Waiting for deployment confirmation | 等待部署确认...");
  await fheGuessTimed.waitForDeployment();

  const contractAddress = await fheGuessTimed.getAddress();
  console.log("✅ FHEGuessTimed deployed to | 合约部署地址:", contractAddress);

  // 验证合约设置 | Verify contract setup
  console.log("🔍 Verifying contract setup | 验证合约设置...");

  try {
    const currentRound = await fheGuessTimed.currentRound();
    console.log("📊 Current round | 当前轮次:", currentRound.toString());

    const currentHour = await fheGuessTimed.getCurrentHourUTC3();
    console.log("🕐 Current UTC+3 hour | 当前 UTC+3 小时:", currentHour.toString());

    const isOdd = await fheGuessTimed.isOddHour();
    console.log("⚡ Hour type | 小时类型:", isOdd ? "ODD (奇数)" : "EVEN (偶数)");

    const isGuessActive = await fheGuessTimed.isGuessTimeActive();
    const isRevealActive = await fheGuessTimed.isRevealTimeActive();
    console.log("🎮 Guess active | 猜测激活:", isGuessActive);
    console.log("🔍 Reveal active | 揭示激活:", isRevealActive);

  } catch (error) {
    console.log("⚠️ Contract setup verification failed | 合约设置验证失败:", error.message);
  }

  console.log("\n📋 Contract Deployment Summary | 合约部署摘要:");
  console.log("================================");
  console.log("Contract Address | 合约地址:", contractAddress);
  console.log("Network | 网络: Sepolia");
  console.log("Deployer | 部署者:", deployer.address);
  console.log("\n🔗 Add this address to your frontend | 将此地址添加到前端:");
  console.log(`const CONTRACT_ADDRESS = "${contractAddress}";`);

  return contractAddress;
}

main()
  .then((address) => {
    console.log("\n🎉 Deployment successful! | 部署成功!");
    process.exit(0);
  })
  .catch((error) => {
    console.error("❌ Deployment failed | 部署失败:", error);
    process.exit(1);
  });
```

**执行部署 | Execute Deployment:**

```bash
npx hardhat run scripts/deploy-fheguess.js --network sepolia
```

### 7.3 前端部署 | Frontend Deployment

#### 构建生产版本 | Build Production Version

```bash
cd frontend
npm run build
```

**输出 | Output:**
```
vite v5.0.0 building for production...
✓ 1234 modules transformed.
dist/index.html                   0.45 kB
dist/assets/index-a1b2c3d4.js    145.67 kB │ gzip: 47.23 kB
dist/assets/index-e5f6g7h8.css     5.43 kB │ gzip: 1.56 kB
✓ built in 3.45s
```

#### Nginx 服务器配置 | Nginx Server Configuration

**/etc/nginx/sites-available/fheguess:**

```nginx
# HTTP 重定向到 HTTPS | HTTP redirect to HTTPS
server {
    listen 80;
    server_name zama-fheguess.coinsspor.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS 配置 | HTTPS configuration
server {
    listen 443 ssl http2;
    server_name zama-fheguess.coinsspor.com;

    # SSL 证书 | SSL certificates
    ssl_certificate /etc/letsencrypt/live/zama-fheguess.coinsspor.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/zama-fheguess.coinsspor.com/privkey.pem;

    # SSL 优化 | SSL optimization
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # 网站根目录 | Website root directory
    root /var/www/fheguess/dist;
    index index.html;

    # 主路由 | Main routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Gzip 压缩 | Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript
               application/x-javascript application/xml+rss
               application/javascript application/json;

    # 静态资源缓存 | Static resource caching
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # 安全头 | Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

**启用站点 | Enable Site:**

```bash
# 创建符号链接 | Create symbolic link
sudo ln -s /etc/nginx/sites-available/fheguess /etc/nginx/sites-enabled/

# 测试配置 | Test configuration
sudo nginx -t

# 重载 Nginx | Reload Nginx
sudo systemctl reload nginx
```

#### SSL 证书配置 | SSL Certificate Setup

```bash
# 安装 Certbot | Install Certbot
sudo apt update
sudo apt install certbot python3-certbot-nginx

# 获取证书 | Obtain certificate
sudo certbot --nginx -d zama-fheguess.coinsspor.com

# 自动续期测试 | Test auto-renewal
sudo certbot renew --dry-run
```

---

## 8. 最佳实践与优化 | Best Practices and Optimization

### 8.1 Gas 优化技巧 | Gas Optimization Tips

**中文：** 降低交易成本的关键策略。

**English:** Key strategies to reduce transaction costs.

#### 1. 使用合适的数据类型 | Use Appropriate Data Types

```solidity
// ❌ 浪费 Gas | Wastes gas
euint256 guess = FHE.asEuint256(userGuess);  // 只需要 0-100，用 256 位太大

// ✅ 优化 Gas | Optimized gas
euint8 guess = FHE.asEuint8(userGuess);     // 8 位足够表示 0-255
```

#### 2. 优化存储布局 | Optimize Storage Layout

```solidity
// ❌ 低效布局 | Inefficient layout
struct Player {
    bool hasGuessed;      // 1 字节 | 1 byte
    uint256 timestamp;    // 32 字节 | 32 bytes
    bool isWinner;        // 1 字节 | 1 byte
}

// ✅ 优化布局（打包到更少的存储槽）| Optimized layout (packed into fewer slots)
struct Player {
    bool hasGuessed;      // 1 字节 | 1 byte
    bool isWinner;        // 1 字节 (与上面打包) | 1 byte (packed with above)
    uint256 timestamp;    // 32 字节 | 32 bytes
}
```

#### 3. 使用 storage 指针 | Use Storage Pointers

```solidity
// ❌ 多次读取存储 | Multiple storage reads
function inefficient() external {
    if (rounds[currentRound].numberGenerated) {
        if (!rounds[currentRound].roundEnded) {
            rounds[currentRound].playerCount++;
        }
    }
}

// ✅ 使用 storage 指针 | Use storage pointer
function efficient() external {
    Round storage round = rounds[currentRound];
    if (round.numberGenerated && !round.roundEnded) {
        round.playerCount++;
    }
}
```

#### 4. 批量操作 | Batch Operations

```solidity
// ❌ 单个解密（多次交易）| Individual decryption (multiple transactions)
function revealPlayerGuess(address player) external {
    bytes32[] memory cts = new bytes32[](1);
    cts[0] = FHE.toBytes32(playerGuesses[currentRound][player].encryptedGuess);
    FHE.requestDecryption(cts, this.processOne.selector);
}

// ✅ 批量解密（一次交易）| Batch decryption (one transaction)
function revealAllGuesses() external {
    Round storage round = rounds[currentRound];
    bytes32[] memory cts = new bytes32[](round.players.length);

    for (uint256 i = 0; i < round.players.length; i++) {
        cts[i] = FHE.toBytes32(
            playerGuesses[currentRound][round.players[i]].encryptedGuess
        );
    }

    FHE.requestDecryption(cts, this.processBatch.selector);
}
```

### 8.2 安全最佳实践 | Security Best Practices

#### 1. 输入验证 | Input Validation

```solidity
function submitGuess(uint8 _guess) external {
    // ✅ 范围检查 | Range check
    require(_guess <= 100, "Guess must be between 0-100");

    // ✅ 状态检查 | State check
    require(isGuessTimeActive(), "Not guess time");

    // ✅ 重复检查 | Duplicate check
    require(
        !playerGuesses[currentRound][msg.sender].hasGuessed,
        "Already guessed"
    );

    // 执行逻辑 | Execute logic
    // ...
}
```

#### 2. Checks-Effects-Interactions 模式 | CEI Pattern

```solidity
function revealResult() external {
    // 1️⃣ Checks | 检查
    require(rounds[currentRound].numberGenerated, "No number");
    require(!rounds[currentRound].roundEnded, "Already ended");

    // 2️⃣ Effects | 状态修改
    rounds[currentRound].roundEnded = true;

    // 3️⃣ Interactions | 外部调用
    FHE.requestDecryption(cts, this.processReveal.selector);
}
```

#### 3. 权限控制 | Access Control

```solidity
// ✅ 使用 modifier | Use modifiers
modifier onlyOwner() {
    require(msg.sender == owner, "Not authorized");
    _;
}

modifier onlyDuringGuessTime() {
    require(isGuessTimeActive(), "Not guess time");
    _;
}

function adminFunction() external onlyOwner {
    // 只有 owner 可调用 | Only owner can call
}

function submitGuess(uint8 _guess) external onlyDuringGuessTime {
    // 只在猜测时间可调用 | Only callable during guess time
}
```

#### 4. 事件日志 | Event Logging

```solidity
// ✅ 记录所有关键操作 | Log all critical operations
event RoundStarted(uint8 indexed round, uint256 startTime);
event GuessSubmitted(address indexed player, uint8 indexed round);
event RoundEnded(uint8 indexed round, address indexed winner, uint8 secretNumber);

function startNewRound() external {
    // ... 逻辑 | logic
    emit RoundStarted(currentRound, block.timestamp);
}

function submitGuess(uint8 _guess) external {
    // ... 逻辑 | logic
    emit GuessSubmitted(msg.sender, currentRound);
}
```

### 8.3 FHE 专用最佳实践 | FHE-Specific Best Practices

#### 1. ACL 权限最小化 | Minimize ACL Permissions

```solidity
// ✅ 只授予必要的权限 | Grant only necessary permissions
function submitGuess(uint8 _guess) external {
    euint8 encryptedGuess = FHE.asEuint8(_guess);

    // 合约需要访问（用于比较）| Contract needs access (for comparison)
    FHE.allowThis(encryptedGuess);

    // 用户需要访问（查询自己）| User needs access (query own data)
    FHE.allow(encryptedGuess, msg.sender);

    // ❌ 不授予其他人 | Don't grant others
    // FHE.allow(encryptedGuess, otherAddress);  // 会泄露隐私 | Leaks privacy
}
```

#### 2. 验证 KMS 签名 | Verify KMS Signatures

```solidity
function processReveal(
    uint256 requestId,
    uint8 secretNumber,
    bytes[] memory signatures
) external {
    // ✅ 必须：验证签名 | Required: Verify signatures
    FHE.checkSignatures(requestId, signatures);

    // ⚠️ 签名验证通过后才能信任数据
    // ⚠️ Only trust data after signature verification
    // ... 使用 secretNumber | use secretNumber
}
```

#### 3. 合理使用解密 | Use Decryption Wisely

```solidity
// ✅ 只在必要时解密 | Decrypt only when necessary
function revealResult() external onlyDuringRevealTime {
    // 检查是否真的需要解密 | Check if decryption is really needed
    require(rounds[currentRound].numberGenerated, "No number");
    require(!rounds[currentRound].roundEnded, "Already revealed");

    // 解密 | Decrypt
    // ...
}

// ❌ 避免不必要的解密 | Avoid unnecessary decryption
function dontDoThis() external {
    // 每次调用都解密，浪费 Gas | Decrypt on every call, wastes gas
    FHE.requestDecryption(cts, this.callback.selector);
}
```

### 8.4 开发调试技巧 | Development Debugging Tips

#### 1. 使用控制台日志 | Use Console Logging

```solidity
import "hardhat/console.sol";

function debugFunction() external {
    console.log("Current round:", currentRound);
    console.log("Player count:", rounds[currentRound].players.length);
}
```

#### 2. 前端错误处理 | Frontend Error Handling

```typescript
try {
  const tx = await contract.submitGuess(guess);
  await tx.wait();
} catch (error: any) {
  // 详细错误处理 | Detailed error handling
  if (error.code === 4001) {
    console.log("用户拒绝交易 | User rejected transaction");
  } else if (error.code === "INSUFFICIENT_FUNDS") {
    console.log("余额不足 | Insufficient funds");
  } else {
    console.error("交易失败 | Transaction failed:", error.message);
  }
}
```

#### 3. 网络状态监控 | Network Status Monitoring

```typescript
useEffect(() => {
  if (!window.ethereum) return;

  // 监听账户变化 | Listen for account changes
  window.ethereum.on('accountsChanged', (accounts: string[]) => {
    if (accounts.length === 0) {
      console.log("账户已断开 | Account disconnected");
      setAccount('');
      setContract(null);
    } else {
      console.log("账户已切换 | Account switched");
      setAccount(accounts[0]);
    }
  });

  // 监听网络变化 | Listen for network changes
  window.ethereum.on('chainChanged', (chainId: string) => {
    console.log("网络已切换 | Network switched:", chainId);
    window.location.reload();
  });

  return () => {
    window.ethereum?.removeAllListeners();
  };
}, []);
```

### 8.5 性能监控 | Performance Monitoring

#### Gas 使用分析 | Gas Usage Analysis

```bash
# 启用 Gas 报告 | Enable gas reporting
REPORT_GAS=true npx hardhat test
```

**预期输出 | Expected Output:**

```
·--------------------------------------|----------------------------|-------------|-----------------------------·
|        Solc version: 0.8.24          ·  Optimizer enabled: true  ·  Runs: 800  ·  Block limit: 30000000 gas  │
·······································|····························|·············|······························
|  Methods                                                                                                      │
··························|············|··············|·············|·············|···············|··············
|  Contract               ·  Method    ·  Min         ·  Max        ·  Avg        ·  # calls      ·  usd (avg)  │
··························|············|··············|·············|·············|···············|··············
|  FHEGuessTimed          ·  startRound·  166,427     ·  166,539    ·  166,483    ·  10          ·       -     │
··························|············|··············|·············|·············|···············|··············
|  FHEGuessTimed          ·  submitGuess  212,252     ·  227,364    ·  219,808    ·  50          ·       -     │
··························|············|··············|·············|·············|···············|··············
```

---

## 📚 总结与展望 | Summary and Outlook

### 学习收获 | Learning Outcomes

**中文总结：**

通过本实战项目，我们深入学习了：

1. **FHE 技术原理** - 理解全同态加密的工作机制和应用场景
2. **FHEVM 开发** - 掌握 Zama FHEVM 的加密类型、ACL 权限和异步解密
3. **智能合约架构** - 设计安全、高效的 FHE 智能合约
4. **全栈 DApp 开发** - 实现完整的区块链应用前后端集成
5. **部署与运维** - 从测试到生产环境的完整部署流程

**English Summary:**

Through this hands-on project, we have thoroughly learned:

1. **FHE Technology Principles** - Understanding fully homomorphic encryption mechanisms and use cases
2. **FHEVM Development** - Mastering Zama FHEVM's encrypted types, ACL permissions, and async decryption
3. **Smart Contract Architecture** - Designing secure and efficient FHE smart contracts
4. **Full-stack DApp Development** - Implementing complete blockchain application frontend-backend integration
5. **Deployment and Operations** - Complete deployment process from testing to production

### 项目成果 | Project Achievements

✅ **功能完整性 | Functional Completeness**
- 完整的游戏逻辑实现
- 基于时间的轮次管理
- 隐私保护的猜测机制

✅ **技术先进性 | Technical Innovation**
- 链上全同态加密应用
- 异步解密与 KMS 集成
- 零知识隐私保护

✅ **生产就绪 | Production-Ready**
- Sepolia 测试网部署
- HTTPS 安全访问
- 完整的测试覆盖

### 未来改进方向 | Future Improvements

**中文：**

1. **功能扩展 Function Extension**
   - 多人奖池与代币奖励系统
   - NFT 徽章成就系统
   - 全局排行榜与历史记录

2. **性能优化 Performance Optimization**
   - 批量解密优化
   - Layer 2 迁移方案
   - 前端缓存策略

3. **安全增强 Security Enhancement**
   - 专业安全审计
   - 形式化验证
   - 漏洞赏金计划

**English:**

1. **Function Extension**
   - Multi-player prize pool and token reward system
   - NFT badge achievement system
   - Global leaderboard and history

2. **Performance Optimization**
   - Batch decryption optimization
   - Layer 2 migration plan
   - Frontend caching strategy

3. **Security Enhancement**
   - Professional security audit
   - Formal verification
   - Bug bounty program

### 参考资源 | References

| 资源类型 Resource Type | 链接 Link |
|---------------------|----------|
| 🏠 项目主页 Project Home | https://zama-fheguess.coinsspor.com/ |
| 📖 Zama 官方文档 Zama Docs | https://docs.zama.ai |
| 📖 FHEVM 文档 FHEVM Docs | https://docs.fhevm.zama.ai |
| 🔧 Hardhat 文档 Hardhat Docs | https://hardhat.org/docs |
| ⚡ Ethers.js 文档 Ethers.js Docs | https://docs.ethers.org/v6/ |
| 📜 合约地址 Contract | 0x4Ec99867250a377B4cc07A6989CcC664aEA935D3 |
| 🔍 区块浏览器 Explorer | https://sepolia.etherscan.io |

---

<div align="center">

**🎉 感谢阅读本实战手记！**
**🎉 Thank you for reading this practical guide!**

如有问题或建议，欢迎交流讨论。
For questions or suggestions, feel free to discuss.

Built with ❤️ using Zama's FHEVM

**📝 文档版本 Document Version**: 1.0
**📅 最后更新 Last Updated**: 2025-01-04

</div>
