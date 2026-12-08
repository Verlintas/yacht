---
title: Syna
owner: personal
flagship: true
status: active
updated: 2026-12-08
stack: [Kotlin, Rust, Compose Multiplatform, UniFFI, MLS, SQLite]
repo: https://github.com/Verlintas/Syna
summary: 自托管、端到端加密的小圈子通讯工具；Android Kotlin/Compose 客户端 + Rust relay，无账号、手机号或云依赖。
---

自托管、端到端加密的小圈子通讯工具。不是又一个“云端聊天 App”：relay 是一个 Rust 单二进制 + SQLite，账号由设备上的 Ed25519 密钥生成，没有账号目录、手机号、邮箱、云 API 或 Google push 依赖。

## 技术要点

| 项 | 说明 |
| --- | --- |
| 平台 | Android、Windows、macOS |
| 架构 | Kotlin/Compose Android 客户端 + Rust relay + 桌面服务端控制台 |
| 加密 | 1:1 使用 X3DH-style handshake + Double Ratchet；群组使用 MLS（RFC 9420） |
| 身份 | Ed25519 设备密钥，Syna ID 由公钥派生；v1 单设备，无账号恢复 |
| 特性 | 加密文本/图片/文件/语音、阅后即焚、回复/编辑/反应/置顶、草稿、本地搜索、50+ 人 MLS 群组、邀请/角色/封禁、QR 换联系人 |
| 网络 | 自托管 relay、WebSocket mailbox events、TLS pinning、无云依赖 |
| 许可 | source-available / semi-open；商用需单独许可 |

## 当前状态

v1 Community release 已可用，包含 Android 客户端、Rust relay 和桌面服务端控制台。项目明确标注 pre-release security notice：尚未外部审计，协议和密码学仍在演进，不建议用于敏感通信。macOS 包未签名，独立审计与 Apple notarization 是 post-v1 工作。

官网：https://syna.software
