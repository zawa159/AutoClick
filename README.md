# AutoClick

Windows で右 Shift を押している間、左クリックを繰り返す AutoHotkey v2 のスクリプトです。開発時は `dev` を取得し、`AutoClick_Key_RShift.ahk` と同じフォルダに `icon_152382_256.png` があることを確認します。

## 構文確認と起動

1. AutoHotkey v2 をインストールします。標準の64ビット版を使う場合は、リポジトリのルートで次のコマンドを実行すると、ホットキーを起動せずに構文を確認できます。

   ```powershell
   & "$env:ProgramFiles\AutoHotkey\v2\AutoHotkey64.exe" /ErrorStdOut /Validate ".\AutoClick_Key_RShift.ahk"
   ```

2. 手動確認では `AutoClick_Key_RShift.ahk` を AutoHotkey v2 で起動し、テスト用のウィンドウで右 Shift を押している間の連打と、キーを離したときの停止を確認します。同じスクリプトが動作中なら、通知領域から先に終了します。
3. 検証後は通知領域の AutoClick アイコンのメニューから終了します。

[開発ルール](AGENTS.md) · [確認状況](TASKS.md)
