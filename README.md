# 天気・海象予報（共有版）— GitHub Pages 用

単一HTML（`index.html`）だけで動く静的版です。APIキー不要。
予報はブラウザから Open-Meteo / 気象庁の公開データを直接取得します。
現在地は端末のGPS（Geolocation）のみを使い、IP推定は使いません。
設定（場所・情報源）は訪問者の端末の localStorage にのみ保存されます。

## 公開手順（未公開の場合）
1. GitHub で新しいリポジトリを作成（例: `weather-sea-forecast`、Public）
2. このフォルダの `index.html` と `README.md` をリポジトリ直下に置く
3. リポジトリ Settings → Pages → Build and deployment → Source: Deploy from a branch / main / (root) を選択
4. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます
   ※ GPS（Geolocation）は https 配信が必須です（GitHub Pages は https なので可）
