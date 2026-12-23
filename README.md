# vyline-theme

> [!IMPORTANT]
> このリポジトリは [nezumi0627/vyline](https://github.com/nezumi0627/vyline) の `themes` パッケージに移りました。Issue と PR はそちらへお願いします。

Vyline のテーマ（VyTheme）プリセット集です。

`@vyline/themes` パッケージとして `THEME_PRESETS` と `VyTheme` 型を提供し、Vyline 本体はこれを読み込むだけ。テーマの追加・変更は本体のリポジトリで行います。

## テーマの追加

1. `src/index.ts` の `THEME_PRESETS` にエントリを追加
2. 必須トークン: `id`, `name`, `accent`, `accentContrast`, `bg`, `surface`, `surface2`, `sidebar`, `text`, `textDim`, `border`, `msgIn`, `msgOut`, `msgInText`, `msgOutText`, `radius`, `chatBg`, `pattern`

## ライセンス

MIT
