YOHAKU MONEY v1.0.0
公開用ファイルは index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png の5点です。
GitHubの公開リポジトリのmainブランチ直下に置き、Settings > Pages > Deploy from a branch > main / (root) > Save。
発行されたURLをiPhoneのSafariで開き、共有 > ホーム画面に追加（Webアプリとして開くが表示される場合はオン）。
記録はlocalStorageに保存。同じオリジンと保存キー yohaku-money:v1 を維持すること。Safariとホーム画面アプリで保存領域が分かれる場合があるため、実際の入力はホーム画面版から開始してください。
アップデートは同じリポジトリのファイルを上書きし、sw.jsのCACHEバージョンと画面のバージョン表記を更新。データスキーマ変更時は移行処理を追加。アップデート前にはバックアップを推奨。
データは同期されません。バックアップJSONは個人情報を含むため公開リポジトリに入れないでください。
