# 「文字でつたエール」(CaptionCam) 仮想カメラドライバー
**Virtual Camera Driver for "CaptionCam"**



[![Latest Release](https://img.shields.io/github/v/release/YNoelRecords/CaptionCam-virtual-camera?label=Latest%20Driver)](https://github.com/NoelRecords/CaptionCam-virtual-camera/releases/latest)

[English](#english) | [日本語](#japanese)

---

<a name="english"></a>

## US English

### ❗ What is this?
This is the companion installer for the **"CaptionCam" (文字でつたエール)** app, which is distributed on the Microsoft Store.

This installer provides the core **virtual camera driver** (`.dll`) that allows other applications (like Teams, Zoom, OBS, and web browsers) to recognize "CaptionCam".

* **Main Application (Microsoft Store):** [**Click here to get the "CaptionCam" app**](https://apps.microsoft.com/detail/9P6HS3NF60HC)

### ✅ Download the Latest Installer
You can download the latest version of the installer from the **[Releases Page](https://github.com/NoelRecords/CaptionCam-virtual-camera/releases/latest)**.

### 🛠️ Installation Steps
1.  Go to the **[Releases Page](https://github.com/NoelRecords/CaptionCam-virtual-camera/releases/latest)**.
2.  Download the `captionCam__virtualCam_installer_vX.X.X.exe` file.
3.  Run the downloaded file.
4.  Windows (UAC) will ask for administrator permission. This is **required** to copy the DLL to `System32` and register it (`regsvr32`). Please click "Yes".
5.  Once finished, please **restart the "CaptionCam" app** from your Start Menu.

### 📄 License
This project is licensed under the [MIT License](LICENSE.md).

---
---

<a name="japanese"></a>

## 🇯🇵 日本語

### ❗ これはなんですか？
これは、Microsoftストアで配布されている**「文字でつたエール (CaptionCam)」**アプリ専用の、コンパニオン・インストーラーです。

このインストーラーは、Teams, Zoom, OBS, Webブラウザなどの外部アプリケーションが「文字でつたエール」を仮想カメラとして認識できるようにするための、中核となる**仮想カメラドライバー**（`.dll`）を提供します。

* **メインアプリ (Microsoft Store):** [**「文字でつたエール」アプリ本体はこちら**](https://apps.microsoft.com/detail/9P6HS3NF60HC)

### ✅ 最新版インストーラーのダウンロード
最新版のインストーラーは、**[リリースページ](https://github.com/NoelRecords/CaptionCam-virtual-camera/releases/latest)** からダウンロードできます。

### 🛠️ インストール手順
1.  **[リリースページ](https://github.com/NoelRecords/CaptionCam-virtual-camera/releases/latest)** に移動します。
2.  `captionCam_installer_vX.X.X.exe` ファイルをダウンロードします。
3.  ダウンロードしたファイルを実行します。
4.  管理者権限（UAC）の許可を求められます。これはDLLを `System32` にコピーし、COM登録（`regsvr32`）するために**必須**です。「はい」をクリックしてください。
5.  インストール完了後、スタートメニューから「文字でつたエール」アプリを**再起動**してください。

### 📄 ライセンス
このプロジェクトは [MIT ライセンス](LICENSE.md) のもとで公開されています。