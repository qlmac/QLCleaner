<div align="center">
  <img src="./screenshots/app-icon.png" width="80" height="80" alt="QuickLight Cleaner (QLCleaner)" />
  <h1>轻量清理 · QuickLight Cleaner</h1>
  <p><strong>看得懂、敢下手的 Mac AI 磁盘空间顾问 / AI Disk Space Advisor & Safe Mac Cleaner</strong></p>
  <p>
    <a href="https://www.qlmf.com/qlcleaner/">官方网站 (中文)</a> ·
    <a href="https://www.qlmf.com/qlcleaner/en/">Official Website (EN)</a> ·
    <a href="https://github.com/qlmac/QLCleaner/releases/latest">下载最新版 / Latest Release</a> ·
    <a href="https://www.qlmf.com/qlcleaner/help/">使用帮助 / Help</a> ·
    <a href="https://www.qlmf.com/qlcleaner/faq/">常见问题 / FAQ</a>
  </p>
  <p><code>macOS 14.0+ · Apple Silicon & Intel Universal · Apple Notarized · 9 Languages</code></p>
  <p>
    <a href="#lang-zh-hans">简体中文</a> ·
    <a href="#lang-en">English</a> ·
    <a href="#lang-zh-hant">繁體中文</a> ·
    <a href="#lang-ja">日本語</a> ·
    <a href="#lang-ko">한국어</a> ·
    <a href="#lang-de">Deutsch</a> ·
    <a href="#lang-es">Español</a> ·
    <a href="#lang-fr">Français</a> ·
    <a href="#lang-pt-br">Português (Brasil)</a>
  </p>
</div>

---

<a id="lang-zh-hans"></a>

## 简体中文 — 轻量清理（QuickLight Cleaner）

**轻量清理（QuickLight Cleaner）** 是一款透明、克制的 Mac 磁盘空间顾问与系统维护工具。不做黑箱式一键猛删，先让您看清每一份空间的真实去向，再把清理项目统一移入废纸篓并随时支持一键放回。

### 核心功能与产品亮点

- **极速底层扫描**：针对 Apple Silicon、固态硬盘多通道与统一内存深度优化，百万级文件首次扫描数秒完成，增量再扫快速刷新。
- **简单与专家双模式**：简单模式三张卡片完成极速清理、人工智能清理与失效启动清理；专家模式提供磁盘分析、应用卸载、启动管理与回收还原。
- **自有 API 脱敏目录解读**：直连您自己的主流大语言模型 API 解读陌生大目录用途，不设自营云端；发送前自动将用户名替换为 `~`，绝不读取文件内容。
- **废纸篓可还原与硬锁保护**：所有清理统一移入废纸篓并在「回收还原」留痕，支持一键放回原处；系统核心、钥匙串、iCloud 云占位文件与聊天记录默认硬锁保护。
- **纯净卸载与启动管理**：识别大型开发工具与套件的深层残留并防误删共享库；集中管理登录项、LaunchAgents 与 LaunchDaemons。
- **菜单栏实时硬件监控与 6 款主题图标**：常驻菜单栏查看磁盘空间、CPU、内存压力、GPU、网速与磁盘读写（官网直装版额外显示温度与风扇转速），内置 6 款明亮应用图标色系。

### 版本说明与系统要求

- **系统要求**：macOS 14.0（Sonoma）及以上，支持 Apple Silicon 与 Intel Mac（Universal 通用安装包），原生支持 9 国语言。
- **授权与版本**：Mac App Store 商店版免费无内购；官网直装版推广期三年内免费使用（免注册一键领取 VIP），解锁纯净应用卸载、系统级启动管理、免密后台维护服务及温度/风扇监控。
- **签名与隐私**：官方直装包均经 Apple Developer ID 签名并通过苹果公证（Notarization），数据默认在本机处理。

### 真实使用截图

#### 简单模式：极速清理、AI 清理与失效启动清理

![简单模式：极速清理、AI 清理与失效启动清理](./screenshots/01-simple-mode.png)

#### 专家模式：磁盘空间分析与自有 API 脱敏解读

![专家模式：磁盘空间分析与自有 API 脱敏解读](./screenshots/02-disk-analysis.png)

#### 应用纯净卸载与套件共享文件保护

![应用纯净卸载与套件共享文件保护](./screenshots/03-app-uninstall.png)

#### 启动项与后台服务集中管理

![启动项与后台服务集中管理](./screenshots/04-startup-manager.png)

#### 菜单栏实时硬件监控与快速清理

![菜单栏实时硬件监控与快速清理](./screenshots/05-menubar-status.png)

### 官方安装包、校验与自动升级说明

本仓库是 **轻量清理（QuickLight Cleaner）** 的官方 macOS 直装安装包与 Sparkle 自动升级分发源（仅包含发布说明、安装包资产与 `appcast.xml`，不包含应用源代码）。镜像仓库：[Gitee](https://gitee.com/qlmac/QLCleaner)。

- 最新安装包下载：[Releases](https://github.com/qlmac/QLCleaner/releases/latest)
- Sparkle 自动更新清单：[`appcast.xml`](https://raw.githubusercontent.com/qlmac/QLCleaner/main/appcast.xml)
- 下载后可在终端校验哈希与 Apple 官方签名：

```bash
shasum -a 256 <下载的安装包.dmg>
codesign --verify --deep --strict --verbose=2 "/Applications/轻量清理.app"
spctl -a -vv "/Applications/轻量清理.app"
```

---

<a id="lang-en"></a>

## English — QuickLight Cleaner (QLCleaner)

**QuickLight Cleaner (QLCleaner)** is a transparent AI disk space advisor and safe Mac maintenance utility. Instead of blind one-click deletion, it shows clearly where your storage goes, explains unfamiliar folders using your own LLM API with privacy redaction, and moves every cleaned item to Trash with one-click recovery.

### Key Features & Highlights

- **Fast Native Scanning**: Engineered for Apple Silicon and fast NVMe SSDs—scans millions of files in seconds with rapid incremental refreshes.
- **Simple & Expert Modes**: Simple Mode handles Quick Clean, AI Cleanup, and Broken Startups in three clear cards; Expert Mode adds Disk Analysis, App Uninstaller, Startup Manager, and Recovery.
- **Bring-Your-Own-API Directory Insights**: Connect your own LLM API directly to explain unfamiliar folders. Usernames are masked to `~` before sending, and file contents are never read.
- **Trash-First Recovery & Hard Locks**: Every cleanup moves items to Trash with a traceable Recovery log for one-click Put Back. System files, Keychain, iCloud stubs, and chat databases are strictly protected.
- **Clean App Uninstaller & Startup Control**: Removes hidden app caches and remnants while protecting shared suite libraries, and manages Login Items, LaunchAgents, and LaunchDaemons.
- **Menu Bar Hardware Monitor & 6 Icon Themes**: Track disk space, CPU, memory pressure, GPU, network, and disk I/O (plus CPU/GPU temperature and fan RPM in the direct edition), with 6 selectable bright app icon themes.

### System Requirements & Licensing

- **Requirements**: macOS 14.0 (Sonoma) or later. Universal binary optimized for Apple Silicon and Intel Macs, in 9 languages.
- **Editions & Licensing**: Free with no in-app purchases on the Mac App Store. The direct edition includes a 3-year promotional VIP license (one-click local activation, no account required) unlocking full App Uninstaller, system-level Startup Manager, and temperature/fan sensors.
- **Security & Privacy**: Signed with an Apple Developer ID certificate and notarized by Apple. Processing stays on your Mac by default.

### Screenshots

| Feature | Preview |
| :--- | :---: |
| **Simple Mode: Quick Clean, AI Cleanup & Broken Startups** | <img src="./screenshots/01-simple-mode.png" width="460" alt="Simple Mode: Quick Clean, AI Cleanup & Broken Startups" /> |
| **Expert Mode: Disk Analysis & Privacy-Redacted AI Explain** | <img src="./screenshots/02-disk-analysis.png" width="460" alt="Expert Mode: Disk Analysis & Privacy-Redacted AI Explain" /> |
| **App Uninstaller with Shared Suite Protection** | <img src="./screenshots/03-app-uninstall.png" width="460" alt="App Uninstaller with Shared Suite Protection" /> |
| **Startup Manager for Login Items & Daemons** | <img src="./screenshots/04-startup-manager.png" width="460" alt="Startup Manager for Login Items & Daemons" /> |
| **Menu Bar Hardware Monitor & Quick Clean** | <img src="./screenshots/05-menubar-status.png" width="460" alt="Menu Bar Hardware Monitor & Quick Clean" /> |

### Releases, Verification & Auto-Updates

This repository hosts official macOS direct-download releases and the Sparkle `appcast.xml` feed for **QuickLight Cleaner (QLCleaner)** (binary distribution only; source code is not included). Mirror: [Gitee](https://gitee.com/qlmac/QLCleaner).

- Latest installer: [Releases](https://github.com/qlmac/QLCleaner/releases/latest) · [Website](https://www.qlmf.com/qlcleaner/en/) · [Help](https://www.qlmf.com/qlcleaner/help/) · [FAQ](https://www.qlmf.com/qlcleaner/faq/)
- Sparkle update feed: [`appcast.xml`](https://raw.githubusercontent.com/qlmac/QLCleaner/main/appcast.xml)

---

<a id="lang-zh-hant"></a>

## 繁體中文

**輕量清理（QuickLight Cleaner）** — 看得懂、敢下手的 Mac AI 磁碟空間顧問。不採黑箱猛刪，所有清理統一移至垃圾桶並支援一鍵還原。

- 針對 Apple Silicon 最佳化，百萬級檔案數秒完成掃描，並支援增量快速更新。
- 提供簡單與專家雙模式，涵蓋磁碟分析、應用程式純淨解除安裝、啟動項管理與回收還原。
- 直連自有大型語言模型 API 脫敏解讀陌生大資料夾用途，不讀取任何檔案內容。
- 系統核心、鑰匙圈、iCloud 佔位檔與聊天紀錄預設硬鎖保護，所有清理均可一鍵放回。
- 常駐選單列即時監控空間、CPU、記憶體壓力、GPU 與溫度風扇，內建 6 款明亮圖示色系。

支援 macOS 14.0 以上（Apple Silicon 與 Intel 通用，經 Apple 公證） · [官方網站](https://www.qlmf.com/qlcleaner/) · [下載最新版](https://github.com/qlmac/QLCleaner/releases/latest)

---

<a id="lang-ja"></a>

## 日本語

**QuickLight Cleaner（QLCleaner）** — 容量の使い道がはっきり分かり、安心して整理できる Mac 向け AI ディスク空間アドバイザーです。

- Apple Silicon に最適化された高速スキャンで、膨大なファイルも数秒で解析します。
- シンプルモードとエキスパートモードを搭載し、ディスク分析・アプリ完全アンインストール・起動項目管理に対応。
- ご自身の LLM API を直接接続し、個人名を伏せたパス情報のみで不明な大容量フォルダの用途を分かりやすく解説します。
- すべての削除項目はゴミ箱へ移動し、復元履歴からワンクリックで元の場所へ戻せます。重要ファイルは強固に保護されます。
- メニューバーで空き容量・CPU・メモリ・GPU・温度・ファン回転数をリアルタイム確認でき、6色のアイコンテーマを切り替え可能です。

対応環境：macOS 14.0 以降（Apple Silicon / Intel ユニバーサル、Apple 公証済み） · [公式サイト](https://www.qlmf.com/qlcleaner/en/) · [最新版をダウンロード](https://github.com/qlmac/QLCleaner/releases/latest)

---

<a id="lang-ko"></a>

## 한국어

**QuickLight Cleaner (QLCleaner)** — 저장 공간의 사용처를 명확히 보여주고 안심하고 정리할 수 있는 Mac용 AI 디스크 공간 어드바이저입니다.

- Apple Silicon에 최적화된 고속 스캔으로 수백만 개의 파일도 몇 초 만에 분석합니다.
- 간편 모드와 전문가 모드를 지원하며 디스크 분석, 앱 완전 제거, 시작 프로그램 관리, 복구 기능을 제공합니다.
- 사용자 본인의 LLM API를 직접 연결해 개인정보가 마스킹된 경로만으로 낯선 대용량 폴더의 용도를 설명합니다.
- 정리한 항목은 모두 휴지통으로 이동하며 복구 기록에서 원클릭으로 되돌릴 수 있고, 핵심 시스템 파일은 안전하게 잠금 보호됩니다.
- 메뉴 막대에서 저장 공간·CPU·메모리·GPU·온도 및 팬 속도를 실시간으로 확인하고 6가지 아이콘 테마를 선택할 수 있습니다.

시스템 요구 사항: macOS 14.0 이상 (Apple Silicon 및 Intel 유니버설, Apple 공증 완료) · [공식 웹사이트](https://www.qlmf.com/qlcleaner/en/) · [최신 버전 다운로드](https://github.com/qlmac/QLCleaner/releases/latest)

---

<a id="lang-de"></a>

## Deutsch

**QuickLight Cleaner (QLCleaner)** — Ein transparenter KI-Speicherberater für macOS, der Speicherfresser verständlich erklärt und jede Bereinigung sicher wiederherstellbar macht.

- Sehr schneller nativer Scan für Apple Silicon und NVMe-SSDs – auch bei Millionen von Dateien in wenigen Sekunden.
- Einfach- und Expertenmodus mit Speicheranalyse, sauberer App-Deinstallation, Autostart-Verwaltung und Wiederherstellung.
- Eigene LLM-API direkt anbinden, um unbekannte Ordner anhand anonymisierter Pfade erklären zu lassen – ohne Dateiinhalte zu lesen.
- Alle bereinigten Objekte landen im Papierkorb und lassen sich per Klick zurücklegen; kritische System- und iCloud-Daten bleiben geschützt.
- Menüleisten-Monitor für Speicher, CPU, RAM, GPU, Temperatur und Lüfter sowie 6 auswählbare App-Icon-Farben.

Erfordert macOS 14.0 oder neuer (Universal für Apple Silicon & Intel, von Apple notarisiert) · [Offizielle Website](https://www.qlmf.com/qlcleaner/en/) · [Neueste Version](https://github.com/qlmac/QLCleaner/releases/latest)

---

<a id="lang-es"></a>

## Español

**QuickLight Cleaner (QLCleaner)** — Asesor de espacio en disco con IA y limpiador seguro para Mac: entiende qué ocupa tu almacenamiento antes de liberar espacio.

- Escaneo nativo ultrarrápido optimizado para Apple Silicon y unidades SSD.
- Modo Simple y Modo Experto con análisis de disco, desinstalación limpia de apps, gestión de inicio y recuperación.
- Conecta tu propia API de IA para explicar carpetas desconocidas enviando solo rutas anonimizadas, sin leer el contenido de tus archivos.
- Cada elemento limpiado se mueve a la Papelera con historial para restaurarlo en un clic, protegiendo siempre archivos del sistema y datos clave.
- Monitor en la barra de menús con espacio libre, CPU, memoria, GPU, temperatura y ventiladores, además de 6 temas de icono.

Requiere macOS 14.0 o posterior (Universal Apple Silicon e Intel, notarizado por Apple) · [Sitio oficial](https://www.qlmf.com/qlcleaner/en/) · [Última versión](https://github.com/qlmac/QLCleaner/releases/latest)

---

<a id="lang-fr"></a>

## Français

**QuickLight Cleaner (QLCleaner)** — Conseiller d'espace disque avec IA et outil d'entretien transparent pour Mac, avec restauration en un clic via la Corbeille.

- Analyse native ultra-rapide optimisée pour Apple Silicon et les SSD modernes.
- Modes Simple et Expert réunissant analyse de disque, désinstallation propre d'applications, éléments de démarrage et récupération.
- Connexion directe à votre propre API LLM pour expliquer les dossiers volumineux inconnus à partir de chemins anonymisés uniquement.
- Tous les éléments nettoyés passent par la Corbeille avec possibilité de remise en place, tandis que les fichiers système restent verrouillés.
- Moniteur dans la barre des menus (disque, CPU, mémoire, GPU, température et ventilateurs) et 6 thèmes d'icône.

Nécessite macOS 14.0 ou ultérieur (Universel Apple Silicon et Intel, notarié par Apple) · [Site officiel](https://www.qlmf.com/qlcleaner/en/) · [Dernière version](https://github.com/qlmac/QLCleaner/releases/latest)

---

<a id="lang-pt-br"></a>

## Português (Brasil)

**QuickLight Cleaner (QLCleaner)** — Consultor de espaço em disco com IA e limpeza segura para Mac: veja claramente o que ocupa espaço antes de limpar.

- Varredura nativa rápida otimizada para Apple Silicon e SSDs, analisando milhões de arquivos em segundos.
- Modos Simples e Especialista com análise de disco, desinstalador limpo de apps, gerenciamento de inicialização e restauração.
- Conecte sua própria API de LLM para explicar pastas desconhecidas usando apenas caminhos anonimizados, sem ler o conteúdo dos arquivos.
- Todos os itens limpos vão para o Lixo com restauração em um clique, mantendo arquivos do sistema e dados críticos protegidos.
- Monitor na barra de menus para disco, CPU, memória, GPU, temperatura e ventoinhas, além de 6 temas de ícone.

Requer macOS 14.0 ou superior (Universal Apple Silicon e Intel, autenticado pela Apple) · [Site oficial](https://www.qlmf.com/qlcleaner/en/) · [Versão mais recente](https://github.com/qlmac/QLCleaner/releases/latest)

---

<div align="center">
  <sub>© QuickLight Mac (qlmf.com) · <a href="https://www.qlmf.com/qlcleaner/">中文官网</a> · <a href="https://www.qlmf.com/qlcleaner/en/">English</a> · <a href="https://www.qlmf.com/qlcleaner/help/">Help</a> · <a href="https://www.qlmf.com/qlcleaner/faq/">FAQ</a></sub>
</div>
