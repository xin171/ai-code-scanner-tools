# ai-code-scanner-tools

> AI 代码扫描工具集，基于 GitHub Actions，支持多扫描器独立调度，手动指定目标仓库扫描。
> Vigil：AI 依赖幻觉、代码模式风险检测
> Trivy：漏洞、密钥、配置错误扫描

## ✨ 功能
- 手动触发，输入目标仓库地址 + 分支，远程扫描（不侵入目标仓库）
- 输出 SARIF 报告，自动上传到 GitHub Code Scanning
- 原始 SARIF 文件打包为 Artifact 下载，本地可用 SARIF Viewer 查看
- 支持公有仓库 / 私有仓库（配置 PAT Token）
- 扫描器互相独立：`vigil-scan.yml`、`trivy-scan.yml`

## 📂 目录结构
  ai-code-scanner-tools/
└── .github/
└── workflows/
├── vigil-scan.yml   # Vigil AI 幻觉扫描
