<p align="center">
  <img src="docs/logo.png" width="180" alt="AutoModpack OSS">
</p>

<h1 align="center">AutoModpack OSS · 签名云同步</h1>

<p align="center">
  面向 <strong>Minecraft 1.20.1（Forge）</strong> 的 AutoModpack 定制版——基于阿里云 OSS 高速分发整合包，全程数字签名校验，不乱动玩家个人文件。
</p>

<p align="center">
  <strong>简体中文</strong> ·
  <a href="README.en.md">English</a> ·
  <a href="https://github.com/PixelMC-Projects/AutoModpack-OSS/issues">反馈问题</a> ·
  <a href="LICENSE">LGPL-3.0</a>
</p>

---

服务器每次更新整合包，直接靠游戏服宽带给玩家同步往往又慢又卡，而让玩家手动解压替换又容易出错。**AutoModpack OSS** 在原版 AutoModpack 基础上接入**私有阿里云 OSS 高速下载**与**独立数字签名校验**——玩家进服自动发现更新，看清变更并确认后高速拉取，兼顾下载速度与客户端安全。

## 核心特性

| 特性 | 说明 |
| --- | --- |
| **阿里云 OSS 高速分发** | 整合包文件托管在阿里云 OSS，不挤占游戏服务器带宽，多人同时进服更新依然满速下载。 |
| **独立发布签名校验** | 发布机离线签名、客户端本地核验每个文件的路径、大小与 SHA-256；即使游戏服遭到入侵也无法伪造推送恶意文件。 |
| **透明授权，尊重玩家控制权** | 首次同步前清晰展示受管目录范围，需玩家主动确认才开始下载；支持随时撤销授权，绝不强制自动重启、退出或重连游戏。 |
| **保护玩家个人文件** | 遇到玩家自己额外安装的模组或本地配置冲突时自动保留原文件并阻止覆盖，绝不悄悄删改个人文件。 |
| **断点复用与零额外依赖** | 下载先进入暂存区，全部校验通过后待下次手动重启生效，断线重连可直接复用已校验文件；无需额外域名或反向代理。 |

## 安装与使用概览

客户端与服务端均需安装同一 Forge `1.20.1` 构建：

1. **服主发布**：在本地发布机用签名私钥生成整合包清单并上传至阿里云 OSS，服务器仅配置 OSS 只读凭据。
2. **客户端预配**：整合包内附带只含公钥与可信发布者信息的 `config/automodpack-oss/trust.json`。
3. **玩家体验**：正常连接服务器 → 看到更新提示并确认授权 → 高速下载完成 → 手动重启游戏即可自动应用更新。

## 进阶文档

- [部署与发布流程](docs/oss-deployment.md) · [安全协议与边界说明](docs/oss-protocol.md) · [发布命令行工具](docs/oss-operator-cli.md) · [开发与测试验证](docs/oss-testing.md)

---

<p align="center">
  基于 <a href="https://github.com/Skidam/AutoModpack">AutoModpack</a> 定制 · 维护：<a href="https://github.com/PixelMC-Projects">PixelMC</a> · 基于 <a href="LICENSE">LGPL-3.0</a> 协议开源
</p>
