# OpenClaw Security Scanner

中英文双版本的 OpenClaw 安全扫描器。

## 目标
一键扫描 OpenClaw 常见高风险问题：
- 明文 API Key / Token
- 危险 Skill / 可疑脚本
- 高风险 cron 配置
- 路由/权限越界
- 公网暴露风险
- 危险文件操作与命令执行

## 定位
- 中文用户开箱即用
- GitHub 友好，目标 3000⭐
- 先做 CLI 版，再做 Dashboard

## MVP（第一版）
1. secrets 扫描
2. cron 风险扫描
3. workspace 路径/命名合规扫描
4. 技能目录风险扫描
5. Markdown / JSON 报告输出

## 输出
- `scan-report.md`
- `scan-report.json`

## 双语路线
- README.md（中文）
- README.en.md（英文）
- docs/zh-CN/
- docs/en/

## 团队分工
- 十七：总控 / 需求 / README / 验收
- zl只狼：安全规则与扫描项设计
- cx阿怪：CLI 开发
- mt大魔头：项目包装、命名、传播文案
- jg沙僧：竞品调研与市场判断

## 验收标准
- 本地一条命令运行
- 能扫出真实风险项
- 输出结果可读、可执行
