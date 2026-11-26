# Korean Reading Lab — MVP

## 起動方法
`index.html` をブラウザで開いてください。iPhoneではHTTPSでホストしたURLをSafariで開くと利用しやすくなります。

## 実装済み
- 記事本文の登録・閲覧・読了管理
- ローカル保存（localStorageを利用した試作実装）
- 語彙保存、意味・メモ編集、記事との紐付け
- 復習カードと自己評価に応じた次回日付更新
- JSONバックアップ・復元
- 5画面のナビゲーション、モバイル向けUI

## MVP上の制約
- URL欄は出典URLの保存用です。本文の自動取得は未接続です。
- AI要約・語彙抽出・文法解析・問題生成・作文添削は未接続です。
- 保存はlocalStorageです。正式版では仕様書どおりIndexedDB/Dexieへ移行してください。
- PWA manifest / Service Workerは未設定です。正式なオフライン対応にはHTTPS配信とService Workerが必要です。
- この記事取り込みは、利用者が権利・利用規約に配慮して取得した本文を貼り付ける方式です。

## 次の開発工程
1. React + TypeScript + Viteへ移行
2. IndexedDB/Dexieの型付きスキーマと移行処理
3. PWA manifest / Service Worker
4. APIサーバー（記事取得・AI教材生成）を接続
5. AI JSON出力のZod検証と生成履歴
