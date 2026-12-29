# Vault Guard

<p align="center">
  <strong>Your Seed. Your Control. Protect What Matters.</strong>
</p>

<p align="center">
  <a href="#lang-en">🇺🇸 English</a> ·
  <a href="#lang-ko">🇰🇷 한국어</a> ·
  <a href="#lang-zh-cn">🇨🇳 简体中文</a> ·
  <a href="#lang-ja">🇯🇵 日本語</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@VaultGuard-inc">
    <img src="https://img.shields.io/badge/YouTube-Official-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube Official">
  </a>
  <a href="https://t.me/vaultguard_Inc1">
    <img src="https://img.shields.io/badge/Telegram-Official-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Official">
  </a>
  <a href="https://t.me/VaultGuard_Inc">
    <img src="https://img.shields.io/badge/Telegram-Support-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Support">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository">
  </a>
</p>

---

<a id="lang-en"></a>

## 🇺🇸 English

### About Vault Guard

**Vault Guard** is a mobile cryptocurrency wallet application designed around local data protection, user-controlled recovery phrases, and device-side encryption.

The application was initially developed for personal use and a small circle of users. Public distribution through GitHub Releases began with version **v3.17.8**.

Vault Guard is provided free of charge.

### Security Architecture

Vault Guard uses cryptographic mechanisms designed to protect sensitive wallet recovery information on the user's device.

| Technology | Purpose |
|---|---|
| AES-256-GCM | Authenticated encryption |
| PBKDF2-HMAC-SHA256 | Password-based key derivation |
| 250,000 iterations | Key derivation work factor |
| Salt | Strengthens password-based key derivation |
| IV / Nonce | Provides unique encryption parameters |
| GCM Authentication Tag | Detects unauthorized data modification |

#### Local Encryption & Decryption

- Mnemonic phrases are encrypted and decrypted locally on the user's device.
- Plaintext mnemonic phrases are never transmitted to our servers.
- Encrypted mnemonic data is also never transmitted to our servers.
- Sensitive mnemonic information remains under the user's local control.

#### Data Privacy

- Vault Guard does not collect GPS coordinates or users' actual location information.
- The server may classify installation types, such as Android APK or PWA, for installation statistics.
- Web installations may be recorded as `Unknown`.
- Installation-type classification is separate from mnemonic processing and does not involve transmitting mnemonic data.

### Downloads

<p>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk">
    <img src="https://img.shields.io/badge/Download-Android%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/Android">
    <img src="https://img.shields.io/badge/Android-Releases-3DDC84?style=for-the-badge&logo=github&logoColor=white" alt="Android Releases">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS">
    <img src="https://img.shields.io/badge/iOS-Releases-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS Releases">
  </a>
</p>

**Android APK:** [Download vault-guard.apk](https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk)

**iOS PWA:** [Open Vault Guard PWA](https://pwa-vaultguard.duckdns.org/)

### Installation

**Android**

1. Download the APK from the official link above.
2. Open the downloaded APK on your Android device.
3. Allow installation from the selected source if prompted.
4. Complete the initial setup.

**iOS (PWA)**

Vault Guard is available on iOS through a Progressive Web App (PWA).

1. Open the official [Vault Guard PWA](https://pwa-vaultguard.duckdns.org/) using Safari.
2. Tap the Share button.
3. Select **Add to Home Screen**.
4. Confirm by tapping **Add**.
5. Launch Vault Guard from your Home Screen.

### Wallet Management

Vault Guard includes the following features:

- **Wallets** — Register and manage wallet recovery information.
- **Seed Vault** — Securely access and manage saved recovery information.
- **Backup & Guide** — Export and import backup files and access usage guidance.

### Security Notice

- Never share your recovery phrase or password with anyone.
- Keep your device and backup files protected.
- Download Vault Guard only through official distribution links.
- The application is provided on an as-is basis, without warranties of any kind.

### Official Links

<p>
  <a href="https://www.youtube.com/@VaultGuard-inc">
    <img src="https://img.shields.io/badge/YouTube-Official_Channel-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube">
  </a>
  <a href="https://t.me/vaultguard_Inc1">
    <img src="https://img.shields.io/badge/Telegram-Official_Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Official">
  </a>
  <a href="https://t.me/VaultGuard_Inc">
    <img src="https://img.shields.io/badge/Telegram-Support-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Support">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

<p align="right"><a href="#vault-guard">⬆ Back to Top</a></p>

---

<a id="lang-ko"></a>

## 🇰🇷 한국어

### Vault Guard 소개

**Vault Guard**는 사용자 중심의 지갑 관리와 기기 내부 데이터 보호를 목적으로 개발된 모바일 암호화폐 지갑 애플리케이션입니다.

복구 문구의 로컬 암호화 및 사용자 주도형 데이터 관리를 핵심 설계 원칙으로 삼고 있습니다.

초기에는 개인적인 사용과 소수의 지인들을 위해 개발되었으며, **v3.17.8부터 GitHub Releases를 통한 공개 배포**를 시작했습니다.

Vault Guard는 무료로 제공됩니다.

### 보안 아키텍처

Vault Guard는 사용자의 민감한 지갑 복구 정보를 보호하기 위해 다음과 같은 암호화 기술을 사용합니다.

| 기술 | 용도 |
|---|---|
| AES-256-GCM | 인증된 데이터 암호화 |
| PBKDF2-HMAC-SHA256 | 비밀번호 기반 암호화 키 파생 |
| 250,000회 반복 | 키 파생 연산 강도 |
| Salt | 비밀번호 기반 키 파생 보안 강화 |
| IV / Nonce | 암호화 과정에 사용되는 고유 파라미터 |
| GCM Authentication Tag | 데이터의 무단 변조 여부 검증 |

#### 로컬 암호화 및 복호화

Vault Guard의 핵심 보안 원칙은 민감한 복구 정보를 사용자 기기 내부에서 처리하는 것입니다.

- 니모닉 평문은 사용자 기기 내부에서 암호화 및 복호화됩니다.
- 니모닉 평문은 서버로 전송되지 않습니다.
- 암호화된 니모닉 데이터 역시 서버로 전송되지 않습니다.
- 민감한 니모닉 정보는 사용자의 로컬 기기 내에서 관리됩니다.

#### 개인정보 및 서버 데이터 처리

- Vault Guard는 GPS 좌표나 사용자의 실제 위치정보를 수집하지 않습니다.
- 서버에서는 설치 통계 및 구분을 위해 Android APK 또는 PWA 등의 설치 유형을 분류할 수 있습니다.
- 웹 설치 방식은 서버 로그에 `Unknown`으로 기록될 수 있습니다.
- 설치 유형 분류는 니모닉 데이터 처리와 별개이며, 니모닉 데이터 전송을 의미하지 않습니다.

### 다운로드 및 릴리스

<p>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk">
    <img src="https://img.shields.io/badge/Android-APK%20Download-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android APK 다운로드">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/Android">
    <img src="https://img.shields.io/badge/Android-Releases-3DDC84?style=for-the-badge&logo=github&logoColor=white" alt="Android 릴리스">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS">
    <img src="https://img.shields.io/badge/iOS-Releases-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 릴리스">
  </a>
</p>

- **Android APK:** [vault-guard.apk 다운로드](https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk)
- **Android 릴리스:** [Android Releases](https://github.com/vaultguard-inc/vault-guard/releases/tag/Android)
- **iOS 릴리스:** [iOS Releases](https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS)
- **iOS PWA:** [Vault Guard 웹 앱 실행](https://pwa-vaultguard.duckdns.org/)

### 설치 방법

**Android**

1. 위 공식 다운로드 링크에서 APK 파일을 내려받습니다.
2. Android 기기에서 다운로드한 APK 파일을 실행합니다.
3. 설치 안내가 표시되면 해당 출처의 앱 설치를 허용합니다.
4. 초기 설정을 완료합니다.

**iOS (PWA)**

Vault Guard는 iOS 환경에서 Progressive Web App(PWA) 방식으로 제공됩니다.

1. iPhone 또는 iPad에서 Safari를 실행합니다.
2. [Vault Guard 공식 PWA](https://pwa-vaultguard.duckdns.org/)에 접속합니다.
3. Safari의 공유 버튼을 누릅니다.
4. **홈 화면에 추가**를 선택합니다.
5. 오른쪽 상단의 추가를 눌러 설치를 완료합니다.
6. 홈 화면에 생성된 Vault Guard 아이콘으로 앱을 실행합니다.

### 주요 기능

- **Wallets** — 지갑 복구 정보 등록 및 관리
- **Seed Vault** — 저장된 복구 정보의 안전한 확인 및 관리
- **Backup & Guide** — 백업 파일 내보내기 및 가져오기, 사용 가이드 제공

### 보안 유의사항

- 니모닉 및 비밀번호를 타인과 공유하지 마세요.
- 기기와 백업 파일을 안전하게 관리하세요.
- 반드시 공식 배포 경로에서 애플리케이션을 내려받으세요.
- 본 애플리케이션은 별도의 명시적 또는 묵시적 보증 없이 현재 상태 그대로 제공됩니다.

### 공식 채널

<p>
  <a href="https://www.youtube.com/@VaultGuard-inc">
    <img src="https://img.shields.io/badge/YouTube-공식%20채널-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube 공식 채널">
  </a>
  <a href="https://t.me/vaultguard_Inc1">
    <img src="https://img.shields.io/badge/Telegram-공식%20채널-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 공식 채널">
  </a>
  <a href="https://t.me/VaultGuard_Inc">
    <img src="https://img.shields.io/badge/Telegram-문의%20및%20지원-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 문의 및 지원">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard">
    <img src="https://img.shields.io/badge/GitHub-저장소-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub 저장소">
  </a>
</p>

<p align="right"><a href="#vault-guard">⬆ 맨 위로</a></p>

---

<a id="lang-zh-cn"></a>

## 🇨🇳 简体中文

### 关于 Vault Guard

**Vault Guard** 是一款以本地数据保护、用户自主掌控助记词以及设备端加密为核心设计理念的移动端加密货币钱包应用。

本应用最初为个人使用及少数用户开发，并从 **v3.17.8** 开始通过 GitHub Releases 公开发布。

Vault Guard 免费提供。

### 安全架构

Vault Guard 使用以下密码学技术保护用户设备中的敏感钱包恢复信息。

| 技术 | 用途 |
|---|---|
| AES-256-GCM | 认证加密 |
| PBKDF2-HMAC-SHA256 | 基于密码的密钥派生 |
| 250,000 次迭代 | 密钥派生计算强度 |
| Salt | 增强密码派生密钥的安全性 |
| IV / Nonce | 加密过程中使用的唯一参数 |
| GCM Authentication Tag | 检测数据是否遭到未经授权的篡改 |

#### 本地加密与解密

- 助记词在用户设备本地进行加密和解密。
- 明文助记词不会发送到服务器。
- 加密后的助记词数据同样不会发送到服务器。
- 敏感助记词信息由用户在本地设备上自行管理。

#### 隐私与服务器数据处理

- Vault Guard 不收集 GPS 坐标或用户的实际位置信息。
- 服务器可以根据安装统计需要区分 Android APK、PWA 等安装类型。
- Web 安装方式可能在服务器日志中记录为 `Unknown`。
- 安装类型分类与助记词数据处理相互独立，不代表助记词数据被上传。

### 下载与发布版本

<p>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk">
    <img src="https://img.shields.io/badge/Android-APK%20下载-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android APK 下载">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/Android">
    <img src="https://img.shields.io/badge/Android-Releases-3DDC84?style=for-the-badge&logo=github&logoColor=white" alt="Android 发布版本">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS">
    <img src="https://img.shields.io/badge/iOS-Releases-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 发布版本">
  </a>
</p>

- **Android APK：** [下载 vault-guard.apk](https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk)
- **Android 发布版本：** [Android Releases](https://github.com/vaultguard-inc/vault-guard/releases/tag/Android)
- **iOS 发布版本：** [iOS Releases](https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS)
- **iOS PWA：** [打开 Vault Guard](https://pwa-vaultguard.duckdns.org/)

### 安装指南

**Android**

1. 通过上方官方链接下载 APK 文件。
2. 在 Android 设备上打开下载的 APK 文件。
3. 如出现提示，请允许安装来自该来源的应用。
4. 完成初始设置。

**iOS（PWA）**

Vault Guard 通过 Progressive Web App（PWA）方式为 iOS 用户提供服务。

1. 在 iPhone 或 iPad 上打开 Safari。
2. 访问 [Vault Guard 官方 PWA](https://pwa-vaultguard.duckdns.org/)。
3. 点击 Safari 的分享按钮。
4. 选择**添加到主屏幕**。
5. 点击右上角的添加，完成安装。
6. 从主屏幕启动 Vault Guard。

### 主要功能

- **Wallets** — 注册和管理钱包恢复信息。
- **Seed Vault** — 安全查看和管理已保存的恢复信息。
- **Backup & Guide** — 导出、导入备份文件并查看使用指南。

### 安全提示

- 请勿向任何人透露您的助记词或密码。
- 请妥善保护您的设备和备份文件。
- 请仅通过官方发布渠道下载应用。
- 本应用按现状提供，不附带任何明示或默示担保。

### 官方渠道

<p>
  <a href="https://www.youtube.com/@VaultGuard-inc">
    <img src="https://img.shields.io/badge/YouTube-官方频道-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube 官方频道">
  </a>
  <a href="https://t.me/vaultguard_Inc1">
    <img src="https://img.shields.io/badge/Telegram-官方频道-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 官方频道">
  </a>
  <a href="https://t.me/VaultGuard_Inc">
    <img src="https://img.shields.io/badge/Telegram-客户支持-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 客户支持">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard">
    <img src="https://img.shields.io/badge/GitHub-代码仓库-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub 仓库">
  </a>
</p>

<p align="right"><a href="#vault-guard">⬆ 返回顶部</a></p>

---

<a id="lang-ja"></a>

## 🇯🇵 日本語

### Vault Guard について

**Vault Guard** は、端末内のデータ保護、ユーザー自身によるリカバリーフレーズの管理、端末側での暗号化を重視して設計されたモバイル暗号資産ウォレットアプリです。

当初は個人利用および少数のユーザー向けに開発され、**v3.17.8 より GitHub Releases を通じた一般公開**を開始しました。

Vault Guard は無料で提供されています。

### セキュリティアーキテクチャ

Vault Guard は、ユーザー端末内の重要なウォレット復元情報を保護するため、以下の暗号技術を採用しています。

| 技術 | 用途 |
|---|---|
| AES-256-GCM | 認証付き暗号化 |
| PBKDF2-HMAC-SHA256 | パスワードベースの鍵導出 |
| 250,000 回の反復 | 鍵導出の計算強度 |
| Salt | パスワードベースの鍵導出の強化 |
| IV / Nonce | 暗号化処理に使用する一意のパラメータ |
| GCM Authentication Tag | 不正なデータ改ざんの検証 |

#### ローカル暗号化と復号

- シードフレーズの暗号化および復号は、ユーザーの端末内で実行されます。
- シードフレーズの平文がサーバーへ送信されることはありません。
- 暗号化されたシードフレーズデータもサーバーへ送信されません。
- 重要なシードフレーズ情報は、ユーザー自身の端末内で管理されます。

#### プライバシーとサーバーデータの取り扱い

- Vault Guard は GPS 座標やユーザーの実際の位置情報を収集しません。
- サーバーでは、インストール統計のために Android APK や PWA などのインストール形式を分類する場合があります。
- Web インストールはサーバーログ上で `Unknown` として記録される場合があります。
- インストール形式の分類はシードフレーズの処理とは独立しており、シードフレーズデータの送信を意味するものではありません。

### ダウンロードとリリース

<p>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk">
    <img src="https://img.shields.io/badge/Android-APK%20Download-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android APK ダウンロード">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/Android">
    <img src="https://img.shields.io/badge/Android-Releases-3DDC84?style=for-the-badge&logo=github&logoColor=white" alt="Android リリース">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS">
    <img src="https://img.shields.io/badge/iOS-Releases-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS リリース">
  </a>
</p>

- **Android APK：** [vault-guard.apk をダウンロード](https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk)
- **Android リリース：** [Android Releases](https://github.com/vaultguard-inc/vault-guard/releases/tag/Android)
- **iOS リリース：** [iOS Releases](https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS)
- **iOS PWA：** [Vault Guard を開く](https://pwa-vaultguard.duckdns.org/)

### インストール方法

**Android**

1. 上記の公式リンクから APK ファイルをダウンロードします。
2. Android 端末でダウンロードした APK ファイルを開きます。
3. 表示された場合は、該当する提供元からのインストールを許可します。
4. 初期設定を完了します。

**iOS（PWA）**

Vault Guard は Progressive Web App（PWA）方式で iOS に対応しています。

1. iPhone または iPad で Safari を開きます。
2. [Vault Guard 公式 PWA](https://pwa-vaultguard.duckdns.org/) にアクセスします。
3. Safari の共有ボタンをタップします。
4. **ホーム画面に追加**を選択します。
5. 右上の追加をタップしてインストールを完了します。
6. ホーム画面から Vault Guard を起動します。

### 主な機能

- **Wallets** — ウォレット復元情報の登録と管理。
- **Seed Vault** — 保存された復元情報の安全な確認と管理。
- **Backup & Guide** — バックアップファイルのエクスポート・インポートおよび利用ガイド。

### セキュリティに関する注意事項

- シードフレーズやパスワードを他人と共有しないでください。
- 端末およびバックアップファイルを安全に管理してください。
- 必ず公式配布リンクからアプリをダウンロードしてください。
- 本アプリケーションは現状有姿で提供され、いかなる明示的または黙示的な保証も伴いません。

### 公式チャンネル

<p>
  <a href="https://www.youtube.com/@VaultGuard-inc">
    <img src="https://img.shields.io/badge/YouTube-公式チャンネル-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube 公式チャンネル">
  </a>
  <a href="https://t.me/vaultguard_Inc1">
    <img src="https://img.shields.io/badge/Telegram-公式チャンネル-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 公式チャンネル">
  </a>
  <a href="https://t.me/VaultGuard_Inc">
    <img src="https://img.shields.io/badge/Telegram-サポート-229ED9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram サポート">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard">
    <img src="https://img.shields.io/badge/GitHub-リポジトリ-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub リポジトリ">
  </a>
</p>

<p align="right"><a href="#vault-guard">⬆ トップへ戻る</a></p>

---

<p align="center">
  <strong>Vault Guard</strong><br>
  Your Seed. Your Control. Protect What Matters.
</p>
