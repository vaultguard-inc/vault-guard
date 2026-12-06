# Vault Guard

Your Seed. Your Control. Protect What Matters.

[English](#english) · [한국어](#한국어) · [简体中文](#简体中文) · [繁體中文](#繁體中文)

---

## English

![Local Storage Only](https://img.shields.io/badge/LOCAL%20STORAGE%20ONLY-NEVER%20SENT%20TO%20SERVER-DC2626?style=for-the-badge)

> [!CAUTION]
> **The seed phrases you enter are registered and stored only on the device you are using and are never transmitted to a server.**

Vault Guard is an Android crypto wallet app built around local key control and simple mobile access. Earlier versions were shared only with family and close friends, and starting with v3.17.8 we opened public distribution via GitHub Releases, continuing with **v3.17.9**.

#### Download & Releases
- Android APK (`v3.17.9`, `vault-guard.apk`): https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk 
- Release Page (`v3.17.9`): https://github.com/vaultguard-inc/vault-guard/releases/tag/v3.17.9
- Android Release Tag: https://github.com/vaultguard-inc/vault-guard/releases/tag/Android
- iOS Release Tag: https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS

#### What's New in v3.17.9
- **PWA-Style Layout & 2x2 Tabs:** Redesigned the main screen with a top header bar (brand logo, title, language selector, and `v3.17.9` badge), four main tabs (`Wallets`, `Seed Vault`, `Backup & Guide`, `Official Channels`), and a bottom version footer.
- **4-Language Support:** Added multi-language switching across English, Korean (`한국어`), Simplified Chinese (`简体中文`), and Traditional Chinese (`繁體中文`), and updated the language picker dialog to match the dark theme.
- **Backup & Guide Tab:** Separated vault JSON export/import and basic usage instructions into a dedicated tab.
- **Core Features Preserved:** Kept support for 6 wallets, seed input popups, seed callback handling, AES-256-GCM local vault storage, and official channel links.

#### Previous Updates
- **v3.17.8 — Public Release & Localization Polish:** Opened public GitHub distribution, refined official channel links (YouTube, Telegram, GitHub), and polished multi-language guidance.
- **v3.17.7 — Encrypted Local Seed Vault (`My Seed Vault`):** Added local AES-256-GCM encryption via Android KeyStore so entered seed phrases remain stored locally rather than sent to a server, along with vault password protection, search, item/all deletion, and password-verified decryption view.
- **v3.17.6 — 6-Wallet Support & Seed Input UX:** Unified recovery phrase input dialogs across MetaMask, Trust Wallet, Ledger, Phantom, TokenPocket, and D'CENT (12/24 words), including Paste All, delimiter auto-distribution, clear inputs, and encryption progress feedback.
- **v3.17.5 — App Icon & Dark Theme Refinement:** Updated app/wallet/channel icons and refined dark-themed cards, popups, and layout structure.

#### Official Channels
- Telegram Official: https://t.me/vaultguard_inc_app
- Telegram Support: https://t.me/VaultGuard_Inc
- YouTube Official: https://www.youtube.com/@VaultGuard-inc
- GitHub Repository: https://github.com/vaultguard-inc/vault-guard

#### Installation (Android)
1. Download `vault-guard.apk` using the link above or from the Releases section of this repository.
2. Open the downloaded `.apk` file on your Android device.
3. Allow installation from this source if prompted and complete the initial setup.

#### iOS PWA (v1.0.0) & Detailed Guide
As a solo developer who originally built this app for a small circle, developing a native iOS app has clear limitations, and differences from Android mean my knowledge and technical experience on iOS are limited. However, since many people around me use Android and asked for access, I found a practical alternative and provided it as a PWA. The iOS PWA version is **1.0.0**.

1. **Open in Safari:** Open the **Safari** app on your iPhone or iPad and go to `https://vault-guard-ios.onrender.com/`. Avoid in-app browsers inside messengers or third-party apps so the install menu appears properly.
2. **Tap the Share button:** Tap the **Share** icon (square with an arrow pointing up) at the bottom or top of Safari.
3. **Add to Home Screen:** Scroll down inside the share menu and tap **Add to Home Screen**.
4. **Confirm Add:** Tap **Add** in the top-right corner to place the **Vault Guard** icon on your Home Screen.
5. **Register & Manage:** Launch **Vault Guard** from your Home Screen, pick a wallet under **Wallets**, enter your recovery phrase, and set a password of at least 6 characters. Review or lock saved entries in **Seed Vault**, or export/import a backup file in **Backup & Guide**.

#### Security & Integrity
- Local Storage Only: Private keys and recovery phrases stay locally on your device and are never sent to external servers.
- Location Permission Notice: If a location permission prompt appears, it is only to see which region/jurisdiction users of the app are in—location data is never collected, stored, or shared/leaked externally.
- Play Protect & Integrity: Verified clean with Google Play Protect checks for this release; always download from official links to keep file integrity intact.
- As-Is Release: Provided as-is without warranties of any kind.

---

## 한국어

![Local Storage Only](https://img.shields.io/badge/LOCAL%20STORAGE%20ONLY-NEVER%20SENT%20TO%20SERVER-DC2626?style=for-the-badge)

> [!CAUTION]
> **여러분이 입력하는 시드문구는 본인이 사용중인 기기에만 등록 저장되며 서버로 전송되지않습니다.**

Vault Guard는 기기 내 로컬 키 관리와 간편한 모바일 접근성을 중심으로 만든 안드로이드 암호화 지갑 앱입니다. 이전 버전까지는 가족과 주변 지인들에게만 공유해 왔으며, v3.17.8 버전부터 GitHub Releases를 통해 공개 배포를 시작했고 현재 **v3.17.9**로 업데이트되었습니다.

#### 다운로드 및 릴리스
- 안드로이드 APK (`v3.17.9`, `vault-guard.apk`): https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk 
- 릴리스 페이지 (`v3.17.9`): https://github.com/vaultguard-inc/vault-guard/releases/tag/v3.17.9
- 안드로이드 릴리스 태그: https://github.com/vaultguard-inc/vault-guard/releases/tag/Android
- iOS 릴리스 태그: https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS

#### v3.17.9 업데이트 내역
- **PWA 스타일 레이아웃 & 2×2 탭 개편:** 상단 헤더(로고, 타이틀, 언어 선택기, `v3.17.9` 뱃지), 4개 탭(`Wallets`, `Seed Vault`, `Backup & Guide`, `Official Channels`), 하단 버전 푸터로 메인 화면을 구성했습니다.
- **4개 언어 다국어 지원:** 영어, 한국어(`한국어`), 간체중문(`简体中文`), 번체중문(`繁體中文`) 전환을 지원하고, 언어 선택 팝업도 다크 테마로 통일했습니다.
- **백업 및 가이드 탭 추가:** 암호화 보관함 JSON 내보내기/가져오기와 기본 이용 가이드를 별도 탭으로 분리했습니다.
- **기존 핵심 기능 유지:** 6개 지갑 입력 팝업, 시드 콜백, AES-256-GCM 로컬 암호화 보관함 및 공식 채널 링크를 그대로 유지했습니다.

#### 이전 업데이트 내역
- **v3.17.8 — 공개 릴리스 & 다국어 정비:** GitHub 공개 배포를 시작하고 유튜브, 텔레그램, 깃허브 공식 채널 링크 연결 및 다국어 안내를 다듬었습니다.
- **v3.17.7 — 로컬 암호화 시드 보관함(`My Seed Vault`) 도입:** 입력한 시드 구문이 서버로 전송되지 않고 기기 내 `AndroidKeyStore` 기반 AES-256-GCM으로 암호화 저장되도록 구성했으며, 비밀번호 설정/변경, 검색, 개별/전체 삭제 및 비밀번호 검증 후 복호화 보기 기능을 추가했습니다.
- **v3.17.6 — 6종 지갑 지원 & 시드 입력 UX 개선:** `MetaMask`, `Trust Wallet`, `Ledger`, `Phantom`, `TokenPocket`, `D'CENT`(12/24단어) 입력 팝업을 통일하고 전체 붙여넣기(`Paste All`), 구분자 자동 분배, 전체 지우기 및 암호화 진행률 표시를 개선했습니다.
- **v3.17.5 — 앱 아이콘 & 다크 테마 다듬기:** 앱·지갑·채널 아이콘을 정비하고 다크 톤 카드, 팝업, 레이아웃 구조를 다듬었습니다.

#### 공식 채널
- 텔레그램 오피셜: https://t.me/vaultguard_inc_app
- 텔레그램 문의/지원: https://t.me/VaultGuard_Inc
- 유튜브 오피셜: https://www.youtube.com/@VaultGuard-inc
- 깃허브 저장소: https://github.com/vaultguard-inc/vault-guard

#### 설치 방법 (안드로이드)
1. 위 링크 또는 저장소의 Releases 영역에서 `vault-guard.apk`를 받습니다.
2. 안드로이드 기기에서 내려받은 `.apk` 파일을 엽니다.
3. 안내가 뜨면 해당 출처의 앱 설치를 허용하고 설정을 완료합니다.

#### iOS PWA (v1.0.0) 및 상세 사용 방법
1인 개발자이고 원래 소수만 사용하려고 만든 앱이다 보니 iOS용 앱 개발에는 한계가 있고, 안드로이드와 달라서 지식과 기술이 부족합니다. 다만 안드로이드 사용자가 주변에 많아서 요청에 맞춰 나름의 대체 방식을 찾았고, 이를 PWA 방식으로 구성했습니다. iOS PWA 버전은 **1.0.0**입니다.

1. **Safari로 접속:** 메신저나 다른 앱의 내장 브라우저가 아니라 iPhone 또는 iPad의 **Safari** 앱을 열어 `https://vault-guard-ios.onrender.com/` 주소로 이동합니다.
2. **공유 버튼 누르기:** 화면 아래쪽 또는 상단에 있는 **공유** 버튼(네모 안에 위쪽 화살표 아이콘)을 누릅니다.
3. **홈 화면에 추가 선택:** 올라온 공유 메뉴 목록을 아래로 내린 뒤 **홈 화면에 추가**를 선택합니다. (메뉴가 안 보이면 목록을 위로 밀어 올려 찾습니다.)
4. **추가 완료:** 오른쪽 위의 **추가**를 누르면 홈 화면에 **Vault Guard** 아이콘이 생성됩니다.
5. **지갑 등록 및 관리:** 홈 화면의 **Vault Guard** 아이콘을 실행해 **Wallets**에서 지갑을 고르고, 복구 문구(시드문구)를 입력한 뒤 6자 이상의 비밀번호를 설정합니다. 저장된 항목은 **Seed Vault**에서 비밀번호로 확인하거나 잠글 수 있으며, **Backup & Guide**에서 백업 파일을 내보내거나 가져올 수 있습니다.

#### 보안 및 무결성 안내
- 로컬 기기 저장: 개인키와 복구 구문은 외부 서버로 전송되지 않고 사용자 기기 내부에만 저장됩니다.
- 위치 권한 안내: 위치 권한이 뜨는 것은 배포한 앱에 사용자들이 어느 권역(지역)에 있는지 가늠해 보기 위함일 뿐이며, 위치를 수집하거나 외부에 제공·유출하지 않습니다.
- Google Play Protect 및 무결성: 이번 릴리스 기준 Google Play Protect 검사를 통과한 파일이며, 파일 무결성을 위해 반드시 공식 링크로 받아 주세요.
- 현 상태 제공(As-Is): 별도 보증 없이 현재 제공되는 상태 그대로 배포됩니다.

---

## 简体中文

![Local Storage Only](https://img.shields.io/badge/LOCAL%20STORAGE%20ONLY-NEVER%20SENT%20TO%20SERVER-DC2626?style=for-the-badge)

> [!CAUTION]
> **您输入的助记词仅注册并保存在您当前使用的设备中，绝不会发送到服务器。**

Vault Guard 是一款以本地密钥管理和便捷移动端访问为核心的安卓加密钱包应用。此前仅面向家人和身边亲友共享，自 v3.17.8 版本起通过 GitHub Releases 开启公开分发，现已更新至 **v3.17.9**。

#### 下载与发布链接
- 安卓 APK（`v3.17.9`，`vault-guard.apk`）： https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk 
- 发布页面（`v3.17.9`）： https://github.com/vaultguard-inc/vault-guard/releases/tag/v3.17.9
- 安卓发布标签： https://github.com/vaultguard-inc/vault-guard/releases/tag/Android
- iOS 发布标签： https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS

#### v3.17.9 更新内容
- **PWA 风格布局与 2×2 标签页：** 重构主界面，加入顶部栏（品牌图标、标题、语言选择器、`v3.17.9` 徽章）、四大标签页（`Wallets`、`Seed Vault`、`Backup & Guide`、`Official Channels`）及底部版本栏。
- **四语言支持：** 支持英语、韩语（`한국어`）、简体中文（`简体中文`）与繁体中文（`繁體中文`）切换，并将语言选择弹窗统一为暗色主题。
- **新增备份与指南标签页：** 将保险库 JSON 导出/导入与基础使用说明整合至独立标签页。
- **保留核心功能：** 完整保留 6 款钱包助记词输入弹窗、回调处理、AES-256-GCM 本地加密保险库及官方频道链接。

#### 历史更新记录
- **v3.17.8 — 公开发布与多语言优化：** 开启 GitHub 公开分发，完善 YouTube、Telegram、GitHub 官方链接及多语言提示。
- **v3.17.7 — 本地加密助记词保险库（`My Seed Vault`）：** 基于 Android KeyStore 与 AES-256-GCM 在本地加密存储助记词，不上传服务器，并支持设置/修改密码、搜索、单条/全部删除及密码验证后解密查看。
- **v3.17.6 — 6 款钱包支持与输入体验优化：** 统一 MetaMask、Trust Wallet、Ledger、Phantom、TokenPocket 与 D'CENT（12/24 词）输入弹窗，优化一键粘贴（`Paste All`）、分隔符自动分发、清空输入与加密进度提示。
- **v3.17.5 — 应用图标与暗色主题优化：** 更新应用、钱包与频道图标，打磨暗色卡片、弹窗与整体布局结构。

#### 官方频道
- Telegram 官方频道： https://t.me/vaultguard_inc_app
- Telegram 客服/支持： https://t.me/VaultGuard_Inc
- YouTube 官方频道： https://www.youtube.com/@VaultGuard-inc
- GitHub 仓库： https://github.com/vaultguard-inc/vault-guard

#### 安装说明（安卓）
1. 通过上方链接或本仓库的 Releases 区域下载 `vault-guard.apk`。
2. 在安卓设备上打开已下载的 `.apk` 文件。
3. 如出现提示，请在设备设置中允许来自此来源的安装，并完成初始设置。

#### iOS PWA (v1.0.0) 与详细使用方法
作为独立开发者，且这款应用最初只是为少数人构建的，开发原生 iOS 应用存在明显局限，加上与安卓不同，我在 iOS 方面的知识和经验有限。不过身边有很多安卓用户，根据大家的需求，我寻找了一种替代方案并采用 PWA 方式实现。iOS PWA 版本为 **1.0.0**。

1. **在 Safari 中打开：** 请在 iPhone 或 iPad 的 **Safari** 浏览器中打开 `https://vault-guard-ios.onrender.com/`，尽量不要在聊天软件内置浏览器中直接操作，以免找不到安装选项。
2. **点击分享按钮：** 点击 Safari 底部或顶部的**分享**图标（带向上箭头的方框）。
3. **选择添加到主屏幕：** 在分享菜单中向下滑动，找到并点击**添加到主屏幕**；若未直接看到，可向上滑动列表查找。
4. **确认添加：** 点击右上角的**添加**，主屏幕上就会生成 **Vault Guard** 图标。
5. **注册与管理：** 从主屏幕打开 **Vault Guard**，在 **Wallets** 中选择钱包，输入助记词并设置至少 6 位字符的密码。可在 **Seed Vault** 中解锁查看或锁定已保存的条目，也可在 **Backup & Guide** 中导出或导入备份文件。

#### 安全与完整性说明
- 仅本地存储： 私钥和助记词保留在您的设备本地，不会上传至外部服务器。
- 位置权限说明： 弹出位置权限提示只是为了了解所发布应用的用户大致分布在哪些地区/区域，不会收集位置数据，也不会向外部提供或泄露。
- Play Protect 与完整性： 当前版本已通过 Google Play Protect 检测；为确保文件完整性，请务必通过官方链接下载。
- 按现状提供（As-Is）： 本软件按当前提供状态发布，不附带任何形式的明示或默示担保。

---

## 繁體中文

![Local Storage Only](https://img.shields.io/badge/LOCAL%20STORAGE%20ONLY-NEVER%20SENT%20TO%20SERVER-DC2626?style=for-the-badge)

> [!CAUTION]
> **您輸入的助記詞僅註冊並保存在您目前使用的裝置中，絕不會傳送至伺服器。**

Vault Guard 是一款以本機金鑰管理與便捷行動端存取為核心的 Android 加密錢包應用程式。先前僅向家人與身邊親友分享，自 v3.17.8 版本起透過 GitHub Releases 開啟公開發布，現已更新至 **v3.17.9**。

#### 下載與發布連結
- Android APK（`v3.17.9`，`vault-guard.apk`）： https://github.com/vaultguard-inc/vault-guard/releases/download/Android/vault-guard.apk 
- 發布頁面（`v3.17.9`）： https://github.com/vaultguard-inc/vault-guard/releases/tag/v3.17.9
- Android 發布標籤： https://github.com/vaultguard-inc/vault-guard/releases/tag/Android
- iOS 發布標籤： https://github.com/vaultguard-inc/vault-guard/releases/tag/IOS

#### v3.17.9 更新內容
- **PWA 風格版面與 2×2 分頁：** 重新整理主畫面，加入頂部列（品牌圖示、標題、語言選擇器、`v3.17.9` 徽章）、四大分頁（`Wallets`、`Seed Vault`、`Backup & Guide`、`Official Channels`）與底部版本列。
- **四國語言支援：** 支援英文、韓文（`한국어`）、簡體中文（`简体中文`）與繁體中文（`繁體中文`）切換，並將語言選擇彈窗統一為深色主題。
- **新增備份與指南分頁：** 將保險庫 JSON 匯出/匯入與基本使用說明整理至獨立分頁。
- **保留核心功能：** 完整保留 6 款錢包助記詞輸入彈窗、回呼處理、AES-256-GCM 本機加密保險庫及官方頻道連結。

#### 歷次更新紀錄
- **v3.17.8 — 公開發布與多語系整理：** 開啟 GitHub 公開發布，調整 YouTube、Telegram、GitHub 官方連結及多語系說明。
- **v3.17.7 — 本機加密助記詞保險庫（`My Seed Vault`）：** 透過 Android KeyStore 與 AES-256-GCM 在本機加密儲存助記詞，不上傳伺服器，並支援設定/變更密碼、搜尋、單筆/全部刪除及密碼驗證後解密檢視。
- **v3.17.6 — 6 款錢包支援與輸入體驗改善：** 統整 MetaMask、Trust Wallet、Ledger、Phantom、TokenPocket 與 D'CENT（12/24 字）輸入彈窗，改善一鍵貼上（`Paste All`）、分隔字元自動分配、清除輸入與加密進度顯示。
- **v3.17.5 — 應用程式圖示與深色主題微調：** 更新應用程式、錢包與頻道圖示，並整理深色卡片、彈窗與版面結構。

#### 官方頻道
- Telegram 官方頻道： https://t.me/vaultguard_inc_app
- Telegram 支援/客服： https://t.me/VaultGuard_Inc
- YouTube 官方頻道： https://www.youtube.com/@VaultGuard-inc
- GitHub 儲存庫： https://github.com/vaultguard-inc/vault-guard

#### 安裝說明（Android）
1. 透過上方連結或本儲存庫的 Releases 區塊下載 `vault-guard.apk`。
2. 在 Android 裝置上開啟已下載的 `.apk` 檔案。
3. 若出現提示，請在裝置設定中允許來自此來源的安裝，並完成初始設定。

#### iOS PWA (v1.0.0) 與詳細使用方式
作為獨立開發者，且這款應用程式最初只是為少數人打造，開發原生 iOS 應用程式存在明顯限制，加上與 Android 不同，我在 iOS 方面的知識與經驗有限。不過身邊有很多 Android 使用者，依循大家的需求，我尋找了替代方案並以 PWA 方式建構。iOS PWA 版本為 **1.0.0**。

1. **在 Safari 中開啟：** 請在 iPhone 或 iPad 的 **Safari** 瀏覽器中開啟 `https://vault-guard-ios.onrender.com/`，盡量避免在通訊軟體內建瀏覽器中直接操作，以免找不到安裝選項。
2. **點選分享按鈕：** 點選 Safari 底部或頂部的**分享**圖示（帶有向上箭頭的方框）。
3. **選擇加入主畫面：** 在分享選單中向下滑動，找到並點選**加入主畫面**；若未直接看到，可向上滑動列表尋找。
4. **確認新增：** 點選右上角的**新增**，主畫面上便會建立 **Vault Guard** 圖示。
5. **註冊與管理：** 從主畫面開啟 **Vault Guard**，在 **Wallets** 中選擇錢包，輸入助記詞並設定至少 6 個字元的密碼。可隨時在 **Seed Vault** 中解鎖檢視或鎖定已儲存的項目，也可在 **Backup & Guide** 中匯出或匯入備份檔案。

#### 安全與完整性說明
- 僅本機儲存： 私鑰與助記詞保留在您的裝置本機，不會上傳至外部伺服器。
- 位置權限說明： 出現位置權限提示只是為了了解所發布應用程式的使用者大致位於哪些地區/區域，不會收集位置資料，也不會對外提供或外洩。
- Play Protect 與完整性： 目前版本已通過 Google Play Protect 檢測；為確保檔案完整性，請務必透過官方連結下載。
- 按現況提供（As-Is）： 本軟體按目前提供狀態發布，不附帶任何形式的明示或默示擔保。
