# elecxzy Slate Light Theme

日本語 | [English](README.en.md)

グラファイトブルーの枠と明るい画面の、落ち着いたライトテーマです。テキストエディタ [elecxzy](https://github.com/kurouna/elecxzy) の配色「Slate Light」を Chrome に移しました。

![新しいタブ](store/screenshot-newtab.png)

![ページの表示](store/screenshot-page.png)

## 配色

| elecxzy の色 | 値 | Chrome で使う場所 |
|---|---|---|
| `titleBarBackground` / `modelineBackground` | `#43566D` | ウィンドウの枠、選んでいないタブ |
| `titleBarForeground` / `modelineForeground` | `#EDF1F6` | 選んでいないタブの文字 (非アクティブなウィンドウでは不透明度 80%) |
| `editorBackground` | `#F8FAFC` | 選んでいるタブ、ツールバー、新しいタブの背景 |
| `editorForeground` | `#212830` | タブ、ブックマーク、ツールバーの文字とアイコン |
| `minibufferBackground` | `#EDF1F5` | アドレスバー (入力中) |
| `minibufferForeground` | `#212830` | アドレスバーの文字 |
| `editorSelection` / `scrollbarForeground` | `#CFDCEA` / `#97A3B0` | 使いません (Chrome のテーマでは変えられません) |

## Chrome の制約

- 入力中でないアドレスバーの色は、Chrome がツールバーの色から自動で決めます (Chrome 159 では `#DBDDDF`)。
- シークレットウィンドウには反映されません。
- ウェブページの中の色は変わりません。
- ウィンドウが非アクティブの間は、タブの右の「+」とタブ検索のボタンが暗く沈んで見えます。Chrome がツールバーのアイコンの色 (`toolbar_button_icon`) から自動で決めるためで、ツールバーのアイコンの読みやすさを優先しています。

## 手元で試す

1. `chrome://extensions` を開き、「デベロッパー モード」をオンにします。
2. 「パッケージ化されていない拡張機能を読み込む」で `theme` フォルダを選びます (Chrome が `theme` に `Cached Theme.pak` を書き込みますが、Git と zip には入りません)。

元に戻すには、`chrome://settings/appearance` でテーマをリセットします。

## ストアに出す zip を作る

`theme/manifest.json` の `version` を上げてから、このフォルダで実行します (ファイル名の版も合わせます)。

```powershell
New-Item -ItemType Directory -Force dist | Out-Null; Compress-Archive -Path theme\manifest.json, theme\icons, theme\_locales -DestinationPath dist\elecxzy-slate-light-theme-1.0.0.zip -Force
```

ストアに入力する文章と画像は [store/LISTING.md](store/LISTING.md) にあります。

## ライセンス

[MIT](LICENSE)
