# Million AI 隐私政策 / Privacy Policy

**生效日期 / Effective date:** 2026-05-11

---

## 中文版

Million AI（以下简称"本 App"）是一款 AI 工作空间 iOS 客户端。我们尊重您的隐私，本政策说明我们会收集哪些信息、为什么收集、以及您拥有的选择。

### 1. 我们收集的信息

- **账号信息**：当您通过"通过 Apple 登录"（Sign in with Apple）登录时，我们会收到 Apple 提供的用户标识符（user identifier）以及您选择共享的邮箱（可为 Apple 中转邮箱）。我们不会获取您的 Apple ID 密码。
- **服务器连接信息**：您手动配置或在局域网内自动发现的 Home Node 服务器地址，仅保存在设备本地，用于建立 App 与您的服务器之间的连接。
- **聊天与工作区内容**：您在本 App 内发送的消息、文件、生成的会话与制品等业务数据，存储在您所连接的 Home Node 服务器（自部署或受信任后端），不会上传至 Million AI 自有服务器。
- **语音转文字**：当您主动按下麦克风按钮时，本 App 调用 iOS 系统的语音识别框架将语音转写为文字填入输入框。原始音频与识别过程由 Apple 处理，详见 Apple 的隐私政策。我们不存储原始音频。
- **相册访问**：仅在您主动点击"保存到相册"时写入相册，本 App 不读取相册中的其他内容。
- **日历访问**：仅在您主动启用日历功能时，本 App 读取您本机日历事件，用于在日程视图中与 AI 排程合并显示。日历内容仅在本设备处理，不上传到 Million AI 自有服务器。
- **本地网络访问**：本 App 使用 Bonjour 在局域网内发现 Home Node 服务器，不收集您的网络环境信息。

### 2. 信息的用途

- 完成账号登录与会话保持
- 与您的 Home Node 服务器建立连接，提供 AI 工作区功能
- 将您主动触发的语音转为文字、保存图片到相册、读取日历事件

### 3. 第三方服务

本 App 在运行时可能与以下第三方服务通信：

- **Apple**：提供"通过 Apple 登录"，受 Apple 隐私政策约束。
- **Supabase**：提供账号鉴权后端，存储您的账号最小标识（user id、邮箱）。
- **AI 模型提供方**（如 Anthropic、OpenAI 等）：仅当您在 Home Node 服务器上配置了对应模型并主动发起 AI 调用时，您的输入会通过 Home Node 服务器转发给对应模型提供方进行推理。模型提供方各自的隐私政策对相关数据负责。

我们不会将您的个人信息出售、出租给任何第三方。

### 4. 数据存储与保留

- **账号信息**：保留至您注销账号为止。
- **业务数据**（聊天、工作区等）：存储于您连接的 Home Node 服务器，您对其拥有完整控制权。
- **设备本地缓存**：删除本 App 即可清除。

### 5. 您的权利

您有权：

- 随时撤销 Apple 登录授权（在 iOS "设置 → Apple ID → 密码与安全性 → 使用您 Apple ID 的 App"）
- 联系我们删除账号与相关数据
- 拒绝授予麦克风、相册、日历、本地网络等权限——本 App 在缺少这些权限时仍可使用其余功能

### 6. 儿童隐私

本 App 不面向 13 岁以下儿童设计，亦不刻意收集其个人信息。

### 7. 政策更新

本政策可能随产品演进而更新。重大变更将在本页面公告，建议您定期回访。

### 8. 联系我们

如对本政策有任何疑问或希望行使您的权利，请联系：

**邮箱：** ziyou0704@gmail.com

---

## English Version

Million AI ("we") is an iOS client for an AI workspace product. This policy explains what information we collect, why, and the choices you have.

### 1. Information we collect

- **Account info**: When you "Sign in with Apple", we receive an Apple-provided user identifier and the email you choose to share (which may be Apple's relay email). We never receive your Apple ID password.
- **Server connection info**: The Home Node server address you manually configure or discover on the local network is stored on-device and used to connect the app to your server.
- **Chat and workspace content**: Messages, files, sessions, and artifacts you create in the app are stored on the Home Node server you connect to (self-hosted or a trusted backend). They are not uploaded to Million AI's own servers.
- **Speech-to-text**: When you tap the microphone button, the app uses iOS speech recognition to transcribe your voice into the input field. Audio and transcription are handled by Apple — see Apple's privacy policy. We do not store raw audio.
- **Photo library**: We only write to your photo library when you explicitly tap "Save to album". We do not read other photos.
- **Calendar**: We only read your local calendar events when you explicitly enable calendar integration, in order to merge them with AI-generated schedules. Calendar data is processed on-device only.
- **Local network**: We use Bonjour to discover Home Node servers on the local network. We do not collect information about your network environment.

### 2. How we use this information

- Sign-in and session continuity
- Connecting to your Home Node server and powering AI workspace features
- User-initiated speech-to-text, saving images to your album, and reading calendar events

### 3. Third-party services

When you use the app, it may communicate with the following third-party services:

- **Apple** — Sign in with Apple. Governed by Apple's privacy policy.
- **Supabase** — Provides the auth backend; stores minimal account identifiers (user id, email).
- **AI providers** (e.g. Anthropic, OpenAI) — Only when you have configured the corresponding model on your Home Node and explicitly invoke AI, your input is forwarded by the Home Node server to that provider for inference. Each provider's privacy policy governs the data they receive.

We do not sell or rent your personal information to any third party.

### 4. Data retention

- Account info: retained until you delete your account.
- Business data (chats, workspaces, etc.): stored on your Home Node server, fully under your control.
- On-device cache: removed when you uninstall the app.

### 5. Your rights

You may:

- Revoke "Sign in with Apple" at any time (iOS Settings → Apple ID → Password & Security → Apps Using Apple ID)
- Contact us to delete your account and associated data
- Decline microphone, photo, calendar, or local network permissions — the app continues to work without those specific features

### 6. Children's privacy

The app is not directed at children under 13. We do not knowingly collect personal information from children under 13.

### 7. Changes to this policy

We may update this policy as the product evolves. Material changes will be posted on this page. Please check back periodically.

### 8. Contact

For questions or requests, please contact:

**Email:** ziyou0704@gmail.com
