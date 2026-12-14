# Mera 桌面版下載

<p><img src="icon.svg" width="72" alt="Mera"></p>

Mera 會在會議中即時產生逐字稿、認出誰在說話、提醒你還能問什麼，會議結束時把摘要和待辦寫好。這裡只放桌面版的安裝檔，每次桌面版更新都會自動發佈新版本。

## 下載最新版

| 系統 | 檔案 |
| --- | --- |
| macOS（Apple 晶片與 Intel） | [mera-desktop-macos-universal.zip](https://github.com/Corvo-hq/mera-releases/releases/latest/download/mera-desktop-macos-universal.zip) |
| Windows 10 以上（64 位元） | [mera-desktop-windows-x86_64.zip](https://github.com/Corvo-hq/mera-releases/releases/latest/download/mera-desktop-windows-x86_64.zip) |
| Linux x86_64（Wayland、X11） | [mera-desktop-linux-x86_64.tar.gz](https://github.com/Corvo-hq/mera-releases/releases/latest/download/mera-desktop-linux-x86_64.tar.gz) |

所有版本：[Releases](https://github.com/Corvo-hq/mera-releases/releases)

## 安裝

**macOS**：解壓縮後把 Mera.app 拖進「應用程式」。目前的版本還沒有經過 Apple 公證，第一次打開時請在 Mera.app 上按右鍵，選「打開」，再按一次「打開」。之後就能直接開。

**Windows**：解壓縮後執行 `Mera.exe`。目前的版本還沒有程式碼簽章，Windows 會跳出 SmartScreen，請按「其他資訊」，再按「仍要執行」。

**Linux**：

```bash
tar -xzf mera-desktop-linux-x86_64.tar.gz
sh mera/install.sh            # 裝到 ~/.local/bin，並加進應用程式選單
sh mera/install.sh --remove   # 移除
```

## 驗證檔案

每個版本都附有 `SHA256SUMS.txt`。把它和安裝檔放在同一個資料夾：

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt          # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS.txt      # macOS
```

Windows（PowerShell）：

```powershell
Get-FileHash .\mera-desktop-windows-x86_64.zip -Algorithm SHA256
```

把顯示的雜湊值和 `SHA256SUMS.txt` 裡的那一行比對。

---

# Mera for the desktop

Mera transcribes your meetings live, knows who is speaking, reminds you what is still worth asking, and has the summary and follow-ups ready when the meeting ends. This repository only holds the desktop installers; a new release is published automatically whenever the desktop app changes.

Download the latest build from the table above or from [Releases](https://github.com/Corvo-hq/mera-releases/releases).

- **macOS**: unzip and move Mera.app to Applications. The app is not notarized yet: the first time, right-click Mera.app, choose Open, then Open again.
- **Windows**: unzip and run `Mera.exe`. It is not code-signed yet: when SmartScreen appears, choose More info, then Run anyway.
- **Linux**: unpack and run `sh mera/install.sh` (`--remove` to uninstall).
- **Checksums**: every release has `SHA256SUMS.txt`; check with `sha256sum -c --ignore-missing SHA256SUMS.txt` (Linux), `shasum -a 256 -c --ignore-missing SHA256SUMS.txt` (macOS) or `Get-FileHash` (Windows).

The source code is not published here. See [LICENSE.md](LICENSE.md) for the terms of use.
