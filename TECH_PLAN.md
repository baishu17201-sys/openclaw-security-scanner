# OpenClaw Security Scanner - CLI MVP 技术方案

> 版本：v1.0.0  
> 作者：cx阿怪  
> 日期：2026-03-21

---

## 一、项目概述

### 1.1 目标
一键扫描 OpenClaw 常见高风险问题，输出可读报告。

### 1.2 MVP 扫描范围
| 模块 | 扫描内容 |
|------|----------|
| `secrets` | API Key / Token / Password 硬编码 |
| `cron` | 高风险定时任务配置 |
| `path` | 路径越界 / 命名不合规 |
| `skill` | 可疑危险 Skill |

### 1.3 输出格式
- `scan-report.md` - 人类可读报告
- `scan-report.json` - 程序化报告

---

## 二、目录结构

```
openclaw-security-scanner/
├── cli/
│   ├── index.js          # CLI 入口
│   ├── commands/
│   │   ├── scan.js       # scan 命令
│   │   └── help.js       # help 命令
│   └── utils/
│       ├── logger.js     # 日志输出
│       └── report.js    # 报告生成
├── scanners/
│   ├── index.js          # 扫描器入口
│   ├── secrets.js        # secrets 扫描
│   ├── cron.js           # cron 扫描
│   ├── path.js           # path 扫描
│   └── skill.js          # skill 扫描
├── rules/
│   ├── secrets.json      # secrets 检测规则
│   ├── cron.json         # cron 检测规则
│   ├── path.json         # path 检测规则
│   └── skill.json        # skill 检测规则
├── templates/
│   ├── report.md         # Markdown 报告模板
│   └── report.json       # JSON 报告模板
├── config/
│   └── default.json      # 默认配置
├── tests/
│   ├── secrets.test.js
│   ├── cron.test.js
│   ├── path.test.js
│   └── skill.test.js
├── package.json
├── README.md
└── README.en.md
```

---

## 三、CLI 命令设计

### 3.1 命令格式
```bash
openclaw-scan <command> [options]
```

### 3.2 命令列表

| 命令 | 说明 | 示例 |
|------|------|------|
| `scan` | 执行扫描 | `openclaw-scan scan` |
| `scan --type secrets` | 单项扫描 | `openclaw-scan scan --type secrets` |
| `scan --type all` | 全量扫描 | `openclaw-scan scan --type all` |
| `scan --format json` | JSON输出 | `openclaw-scan scan --format json` |
| `scan --format md` | Markdown输出 | `openclaw-scan scan --format md` |
| `scan --output ./report` | 指定输出目录 | `openclaw-scan scan --output ./report` |
| `scan --verbose` | 详细输出 | `openclaw-scan scan --verbose` |
| `help` | 帮助 | `openclaw-scan help` |

### 3.3 完整命令示例
```bash
# 全量扫描，Markdown报告
openclaw-scan scan --type all --format md --output ./report

# secrets扫描，JSON报告
openclaw-scan scan --type secrets --format json

# 单项扫描，详细输出
openclaw-scan scan --type cron --verbose
```

---

## 四、输入输出设计

### 4.1 输入（扫描目标）

| 输入项 | 类型 | 说明 | 默认值 |
|--------|------|------|--------|
| `scanType` | string | 扫描类型 | `all` |
| `workspace` | string | 工作区路径 | `~/.openclaw` |
| `format` | string | 报告格式 | `md` |
| `output` | string | 输出目录 | `./scan-report` |

### 4.2 输出（报告结构）

#### Markdown 报告结构
```markdown
# OpenClaw Security Scan Report

**扫描时间**：2026-03-21 10:00:00
**扫描范围**：all
**风险等级**：HIGH

---

## 风险汇总

| 等级 | 数量 |
|------|------|
| HIGH | 3 |
| MEDIUM | 5 |
| LOW | 2 |

---

## HIGH 风险详情

### 1. [secrets] API Key 硬编码
- **文件**：`/path/to/file.js`
- **行号**：23
- **风险内容**：`const apiKey = 'sk-1234567890...'`
- **建议**：使用环境变量 `process.env.API_KEY`

---

## 扫描器信息

- 版本：1.0.0
- 扫描耗时：1.23s
```

#### JSON 报告结构
```json
{
  "meta": {
    "version": "1.0.0",
    "timestamp": "2026-03-21T10:00:00Z",
    "scanType": "all",
    "duration": 1234
  },
  "summary": {
    "HIGH": 3,
    "MEDIUM": 5,
    "LOW": 2,
    "total": 10
  },
  "findings": [
    {
      "id": "SECRET-001",
      "severity": "HIGH",
      "type": "secrets",
      "title": "API Key 硬编码",
      "file": "/path/to/file.js",
      "line": 23,
      "content": "const apiKey = 'sk-1234567890...'",
      "suggestion": "使用环境变量 process.env.API_KEY"
    }
  ]
}
```

---

## 五、MVP 模块拆分

### 5.1 模块依赖关系

```
┌─────────────────────────────────────────────────────────────┐
│                        CLI Entry                            │
│                      (cli/index.js)                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Scan Command                            │
│                    (commands/scan.js)                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Scanner Manager                           │
│                    (scanners/index.js)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ secrets  │  │   cron    │  │   path   │  │  skill   │ │
│  │ scanner  │  │  scanner  │  │ scanner  │  │ scanner  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Report Generator                         │
│                    (utils/report.js)                        │
│              ┌──────────┐  ┌──────────┐                    │
│              │  Markdown │  │   JSON   │                    │
│              │ Generator │  │ Generator│                    │
│              └──────────┘  └──────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 核心模块说明

#### 5.2.1 CLI Entry (`cli/index.js`)
```javascript
#!/usr/bin/env node

const { Command } = require('commander');
const scan = require('./commands/scan');

const program = new Command();

program
  .name('openclaw-scan')
  .description('OpenClaw Security Scanner - CLI')
  .version('1.0.0');

program.addCommand(scan);

program.parse(process.argv);
```

#### 5.2.2 Secrets Scanner (`scanners/secrets.js`)
**功能**：检测明文 API Key / Token / Password

**检测规则**：
```json
{
  "patterns": [
    { "name": "OpenAI API Key", "regex": "sk-[0-9a-zA-Z]{32,}" },
    { "name": "AWS Access Key", "regex": "AKIA[0-9A-Z]{16}" },
    { "name": "Generic Secret", "regex": "(?i)(password|passwd|pwd)\\s*[:=]\\s*['\"][^'\"]+['\"]" },
    { "name": "JWT Token", "regex": "eyJ[A-Za-z0-9-_]+\\.eyJ[A-Za-z0-9-_]+" }
  ],
  "excludeDirs": ["node_modules", ".git", "dist"]
}
```

**输出格式**：
```javascript
{
  id: 'SECRET-001',
  severity: 'HIGH',
  type: 'secrets',
  file: '/path/to/file.js',
  line: 23,
  match: 'const apiKey = "sk-1234567890abcdefghijklmnop"',
  suggestion: '使用 process.env.API_KEY 替代'
}
```

#### 5.2.3 Cron Scanner (`scanners/cron.js`)
**功能**：检测高风险定时任务配置

**检测规则**：
```json
{
  "highRisk": [
    { "pattern": "*/1 * * * *", "reason": "每分钟执行，频率过高" },
    { "pattern": "rm -rf", "reason": "危险删除命令" },
    { "pattern": "exec|eval", "reason": "动态执行风险" }
  ],
  "checkItems": [
    "执行频率是否合理",
    "是否包含危险命令",
    "是否在非活跃时段执行"
  ]
}
```

#### 5.2.4 Path Scanner (`scanners/path.js`)
**功能**：检测路径越界和命名不合规

**检测规则**：
```json
{
  "allowedDirs": ["~/.openclaw/workspace-cx"],
  "blockedPatterns": ["../", "~/", "/etc/", "/root/"],
  "namingConvention": "^[a-zA-Z0-9_-]+$"
}
```

#### 5.2.5 Skill Scanner (`scanners/skill.js`)
**功能**：检测可疑危险 Skill

**检测规则**：
```json
{
  "dangerousPatterns": [
    { "name": "exec 调用", "pattern": "child_process|exec\\(|spawn\\(" },
    { "name": "文件写入", "pattern": "writeFile|createWriteStream" },
    { "name": "网络请求", "pattern": "fetch\\(|axios|http\\.request" }
  ],
  "suspiciousNames": ["hack", "exploit", "bypass", "crack"]
}
```

---

## 六、报告生成模块

### 6.1 Report Generator (`utils/report.js`)

```javascript
const fs = require('fs');
const path = require('path');
const markdownTemplate = require('../templates/report.md');
const jsonTemplate = require('../templates/report.json');

class ReportGenerator {
  constructor(format = 'md', outputDir = './scan-report') {
    this.format = format;
    this.outputDir = outputDir;
    this.ensureOutputDir();
  }

  generate(findings) {
    const report = this.format === 'json'
      ? this.generateJSON(findings)
      : this.generateMarkdown(findings);

    this.writeReport(report);
    return report;
  }

  generateMarkdown(findings) {
    // 渲染 Markdown 模板
  }

  generateJSON(findings) {
    // 渲染 JSON 模板
  }

  writeReport(content) {
    const filename = `scan-report.${this.format}`;
    const filepath = path.join(this.outputDir, filename);
    fs.writeFileSync(filepath, content, 'utf-8');
  }
}

module.exports = ReportGenerator;
```

---

## 七、验证方案

### 7.1 本地测试命令
```bash
# 测试 secrets 扫描
node cli/index.js scan --type secrets --verbose

# 测试全量扫描
node cli/index.js scan --type all --output ./test-report

# 验证报告生成
cat ./test-report/scan-report.md
cat ./test-report/scan-report.json
```

### 7.2 预期输出
```
✅ Secrets Scanner: 3 findings
✅ Cron Scanner: 1 finding
✅ Path Scanner: 0 findings
✅ Skill Scanner: 2 findings

📊 Total: 6 risks found
📄 Report saved: ./scan-report/scan-report.md
📄 Report saved: ./scan-report/scan-report.json
```

---

## 八、下一步行动

| 阶段 | 任务 | 负责人 | 状态 |
|------|------|--------|------|
| 1 | 项目初始化 (package.json, 目录结构) | cx阿怪 | ⏳ |
| 2 | 实现 Secrets Scanner | cx阿怪 | ⏳ |
| 3 | 实现 Cron Scanner | cx阿怪 | ⏳ |
| 4 | 实现 Path Scanner | cx阿怪 | ⏳ |
| 5 | 实现 Skill Scanner | cx阿怪 | ⏳ |
| 6 | 实现报告生成器 | cx阿怪 | ⏳ |
| 7 | 集成测试 | cx阿怪 | ⏳ |
| 8 | 真实环境验证 | cx阿怪 + zl只狼 | ⏳ |

---

## 九、技术栈

- **运行时**：Node.js 18+
- **CLI框架**：Commander.js
- **输出格式**：Markdown + JSON
- **测试**：Jest
- **代码规范**：ESLint
