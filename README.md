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
  <a href="https://giveth.io/project/vaultguard">
    <img src="https://img.shields.io/badge/Giveth-Donate-5326EC?style=for-the-badge&logo=ethereum&logoColor=white" alt="Giveth Donate">
  </a>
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

<p align="center">
  <img src="assets/screenshot-1.png" width="180" alt="Vault Guard Screenshot 1" />
  <img src="assets/screenshot-2.png" width="180" alt="Vault Guard Screenshot 2" />
  <img src="assets/screenshot-3.png" width="180" alt="Vault Guard Screenshot 3" />
  <img src="assets/screenshot-4.png" width="180" alt="Vault Guard Screenshot 4" />
  <img src="assets/screenshot-5.png" width="180" alt="Vault Guard Screenshot 5" />
</p>

---

<a id="lang-en"></a>

## 🇺🇸 English

### About Vault Guard

**Vault Guard** is not a cryptocurrency wallet app—it is a **Seed Vault** designed to encrypt and manage recovery phrases locally on the user's device.

It does not connect to wallets or broadcast transactions. Instead, it provides preset formats for major wallet ecosystems, and users can enter a 12-word or 24-word phrase into the matching slot and encrypt it even if they do not actively use that wallet.



- **12-word presets:** MetaMask, Trust Wallet, Ledger, Phantom, TokenPocket
- **24-word preset:** D'CENT

Vault Guard is free and was originally built by a solo developer with no investors and no initial plan for public distribution. Because of that history, the iOS PWA uses a dynamic DNS domain (`duckdns.org`) rather than a commercial enterprise domain.

### Security Architecture

| Technology | Purpose |
|---|---|
| AES-256-GCM | Authenticated encryption |
| PBKDF2-HMAC-SHA256 | Password-based key derivation |
| 250,000 iterations | Key derivation work factor |
| Salt | Strengthens password-based key derivation |
| IV / Nonce | Provides unique encryption parameters |
| GCM Authentication Tag | Detects unauthorized data modification |

#### Local Encryption & Privacy



- Mnemonic phrases are encrypted and decrypted strictly on the user's device.
- Neither plaintext nor encrypted mnemonic phrases are transmitted to our servers.
- The app requests no permissions upon installation and does not collect or store any user data.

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



- **Android APK:** [vault-guard.apk](https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk)
- **iOS PWA:** [Vault Guard PWA](https://pwa-vaultguard.duckdns.org/)

### Installation

**Android**



1. Download `vault-guard.apk` from the official link above.
2. Open the APK on your Android device and allow installation from that source if prompted.
3. Complete the initial setup.

**iOS (PWA)**



1. Open [Vault Guard PWA](https://pwa-vaultguard.duckdns.org/) in Safari.
2. Tap the **Share** button.
3. Select **Add to Home Screen**.
4. Confirm by tapping **Add** in the top-right corner, then launch from your Home Screen.

### Support Vault Guard

Vault Guard is free and local-first. If you would like to support security hardening, backup/device testing, documentation, and maintenance, you can donate directly on [Giveth](https://giveth.io/project/vaultguard).

### Security Notice & Disclaimer



- Never share your recovery phrase or password with anyone.
- Keep your device and backup files protected.
- Download only from official links.
- Provided **as-is**, without warranties of any kind.

### Official Links

<p>
  <a href="https://giveth.io/project/vaultguard">
    <img src="https://img.shields.io/badge/Giveth-Donate-5326EC?style=for-the-badge&logo=ethereum&logoColor=white" alt="Giveth Donate">
  </a>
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

**Vault Guard**는 코인 지갑 앱이 아니라 시드 구문을 기기 로컬에서 암호화해 보관하는 **Seed Vault**입니다.

지갑 연결이나 트랜잭션 전송 기능을 제공하지 않으며, 주요 지갑 규격별 입력 슬롯을 제공할 뿐입니다. 사용 중인 지갑이 없어도 12단어 또는 24단어 구문을 맞는 칸에 넣고 암호화할 수 있습니다.



- **12단어 지원:** MetaMask, Trust Wallet, Ledger, Phantom, TokenPocket
- **24단어 지원:** D'CENT

본 프로젝트는 무료로 제공되며, 투자자 없는 **1인 개발**로 시작했고 처음부터 외부 배포를 염두에 두지 않았습니다. 이 때문에 iOS PWA 역시 상용 도메인 대신 `duckdns.org` 도메인을 사용합니다.

### 보안 아키텍처

| 기술 | 용도 |
|---|---|
| AES-256-GCM | 인증된 데이터 암호화 |
| PBKDF2-HMAC-SHA256 | 비밀번호 기반 암호화 키 파생 |
| 250,000회 반복 | 키 파생 연산 강도 |
| Salt | 비밀번호 기반 키 파생 보안 강화 |
| IV / Nonce | 암호화 과정에 사용되는 고유 파라미터 |
| GCM Authentication Tag | 데이터 무단 변조 여부 검증 |

#### 로컬 암호화 및 개인정보



- 니모닉 암호화·복호화는 사용자 기기 내부에서만 처리됩니다.
- 평문 및 암호화된 니모닉 데이터는 서버로 전송되지 않습니다.
- 앱 설치 시 어떠한 권한도 요청하지 않으며, 데이터를 수집/저장하지 않습니다.

### 다운로드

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
- **iOS PWA:** [Vault Guard 웹 앱 실행](https://pwa-vaultguard.duckdns.org/)

### 설치 방법

**Android**



1. 위 공식 링크에서 `vault-guard.apk`를 내려받습니다.
2. APK를 실행하고 안내에 따라 해당 출처의 설치를 허용합니다.
3. 초기 설정을 완료합니다.

**iOS (PWA)**



1. Safari에서 [Vault Guard PWA](https://pwa-vaultguard.duckdns.org/)를 엽니다.
2. **공유** 버튼을 누릅니다.
3. **홈 화면에 추가**를 선택합니다.
4. 오른쪽 상단의 **추가**를 눌러 설치를 완료한 뒤 홈 화면 아이콘으로 실행합니다.

### 후원 및 지원

Vault Guard는 무료 로컬 시드 볼트입니다. 보안 점검, 백업·기기 테스트, 문서화 및 유지보수를 응원하신다면 [Giveth](https://giveth.io/project/vaultguard)에서 후원하실 수 있습니다.

### 보안 유의사항 및 고지



- 니모닉과 비밀번호를 타인과 공유하지 마세요.
- 기기와 백업 파일을 안전하게 보관하세요.
- 공식 배포 경로만 이용하세요.
- 별도의 명시적·묵시적 보증 없이 현재 상태 그대로 제공됩니다.

### 공식 채널

<p>
  <a href="https://giveth.io/project/vaultguard">
    <img src="https://img.shields.io/badge/Giveth-후원하기-5326EC?style=for-the-badge&logo=ethereum&logoColor=white" alt="Giveth 후원하기">
  </a>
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

**Vault Guard** 不是加密货币钱包应用，而是用于在设备本地加密保存助记词的 **Seed Vault**。

它不连接钱包，也不广播交易，仅提供主流钱包对应的输入格式。即使没有使用对应钱包，也可以将 12 词或 24 词填入相应栏位进行加密。



- **12 词支持：** MetaMask、Trust Wallet、Ledger、Phantom、TokenPocket
- **24 词支持：** D'CENT

本项目免费提供，最初由**个人开发**、无投资方，且起初并无对外分发计划。因此 iOS PWA 使用的是 `duckdns.org` 域名，而非商业域名。

### 安全架构

| 技术 | 用途 |
|---|---|
| AES-256-GCM | 认证加密 |
| PBKDF2-HMAC-SHA256 | 基于密码的密钥派生 |
| 250,000 次迭代 | 密钥派生计算强度 |
| Salt | 增强密码派生密钥的安全性 |
| IV / Nonce | 加密过程中使用的唯一参数 |
| GCM Authentication Tag | 检测数据是否遭到未经授权的篡改 |

#### 本地加密与隐私



- 助记词仅在用户设备本地加密和解密。
- 明文与加密后的助记词均不会发送到服务器。
- 安装应用时不请求任何权限，也不会收集或存储任何数据。

### 下载

<p>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk">
    <img src="https://img.shields.io/badge/Android-APK%20Download-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android APK 下载">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/Android">
    <img src="https://img.shields.io/badge/Android-Releases-3DDC84?style=for-the-badge&logo=github&logoColor=white" alt="Android 发布版本">
  </a>
  <a href="https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS">
    <img src="https://img.shields.io/badge/iOS-Releases-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 发布版本">
  </a>
</p>



- **Android APK：** [下载 vault-guard.apk](https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk)
- **iOS PWA：** [打开 Vault Guard PWA](https://pwa-vaultguard.duckdns.org/)

### 安装指南

**Android**



1. 通过上方官方链接下载 `vault-guard.apk`。
2. 打开 APK，如提示则允许安装来自该来源的应用。
3. 完成初始设置。

**iOS（PWA）**



1. 在 Safari 中打开 [Vault Guard PWA](https://pwa-vaultguard.duckdns.org/)。
2. 点击**分享**按钮。
3. 选择**添加到主屏幕**。
4. 点击右上角**添加**完成安装，随后从主屏幕启动。

### 支持项目

Vault Guard 为免费本地工具。如果您希望支持安全加固、测试、文档完善与维护，可通过 [Giveth](https://giveth.io/project/vaultguard) 进行捐赠。

### 安全提示与免责声明



- 请勿向任何人泄露助记词或密码。
- 请妥善保管设备与备份文件。
- 请仅通过官方渠道下载。
- 按现状提供，不附带任何明示或默示担保。

### 官方渠道

<p>
  <a href="https://giveth.io/project/vaultguard">
    <img src="https://img.shields.io/badge/Giveth-捐赠支持-5326EC?style=for-the-badge&logo=ethereum&logoColor=white" alt="Giveth 捐赠支持">
  </a>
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

**Vault Guard** は暗号資産ウォレットアプリではなく、リカバリーフレーズを端末ローカルで暗号化して保管する **Seed Vault** です。

ウォレット接続やトランザクション送信は行わず、主要ウォレット規格に合わせた入力枠を提供します。該当ウォレットを使っていなくても、12語または24語のフレーズを対応欄へ入力して暗号化できます。



- **12語対応：** MetaMask、Trust Wallet、Ledger、Phantom、TokenPocket
- **24語対応：** D'CENT

本プロジェクトは無料で提供されており、投資家なしの**個人開発**として始まり、当初は外部公開を想定していませんでした。そのため iOS PWA は商用ドメインではなく `duckdns.org` を利用しています。

### セキュリティアーキテクチャ

| 技術 | 用途 |
|---|---|
| AES-256-GCM | 認証付き暗号化 |
| PBKDF2-HMAC-SHA256 | パスワードベースの鍵導出 |
| 250,000 回の反復 | 鍵導出の計算強度 |
| Salt | パスワードベースの鍵導出の強化 |
| IV / Nonce | 暗号化処理に使用する一意のパラメータ |
| GCM Authentication Tag | 不正なデータ改ざんの検証 |

#### ローカル暗号化とプライバシー



- 暗号化・復号はすべてユーザー端末内で実行されます。
- 平文・暗号化済みフレーズともにサーバーへ送信されません。
- アプリのインストール時にいかなる権限も要求せず、データの収集・保存も行いません。

### ダウンロード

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
- **iOS PWA：** [Vault Guard PWA を開く](https://pwa-vaultguard.duckdns.org/)

### インストール手順

**Android**



1. 上記公式リンクから `vault-guard.apk` をダウンロードします。
2. APK を開き、案内に従って提供元からのインストールを許可します。
3. 初期設定を完了します。

**iOS（PWA）**



1. Safari で [Vault Guard PWA](https://pwa-vaultguard.duckdns.org/) を開きます。
2. **共有**ボタンをタップします。
3. **ホーム画面に追加**を選択します。
4. 右上の**追加**をタップしてインストールを完了し、ホーム画面から起動します。

### サポート・寄付

Vault Guard は無料のローカル型ツールです。セキュリティ強化やテスト、ドキュメント整備、保守を応援いただける場合は [Giveth](https://giveth.io/project/vaultguard) から寄付できます。

### セキュリティ注意事項と免責事項



- シードフレーズやパスワードを他人に共有しないでください。
- 端末とバックアップファイルを安全に管理してください。
- 公式リンクのみから入手してください。
- 明示・黙示を問わずいかなる保証もなく、現状有姿で提供されます。

### 公式チャンネル

<p>
  <a href="https://giveth.io/project/vaultguard">
    <img src="https://img.shields.io/badge/Giveth-寄付する-5326EC?style=for-the-badge&logo=ethereum&logoColor=white" alt="Giveth 寄付する">
  </a>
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
