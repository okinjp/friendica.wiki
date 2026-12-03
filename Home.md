# Friendica (ien) へようこそ

これは、分散型SNSソフトウェア **Friendica** の非公式フォーク (ien) の日本語Wikiです。

このフォークは、 Friendica に次の機能を実装しています。

- **絵文字リアクション** — 「いいね」だけでなく、Unicode絵文字や
  カスタム絵文字で投稿に反応でき、その反応が他のサーバーにも届くこと
- **カスタム絵文字** — サーバー独自の絵文字を登録・管理し、投稿や
  リアクション、表示名の中で使えること

日本語コミュニティのためのフォークとして整備しています。Issue と PR は日本語優先です。
（英語も受け入れます）。

## 現在の状態

| 項目 | 内容 |
| --- | --- |
| ベース | Friendica 2026.08-rc |
| 保守開発 | okinjp |
| 動作確認範囲 | Web UI と サーバー側 API |
| 設計 | コアへの最低限の変更とアドオンでの拡張 |

フォークの変更は、アドオンが無効・未導入でもコアがエラーにならないように作られています。
公開サーバー[いえのでぃか（`ien.okin-jp.net`）](https://ien.okin-jp.net)で、実際に試すことも出来ます。

## 探索

1. [フォークの違い](Fork-Differences) — 上流と何が違うのか
2. [導入手順](Installation) — 新規導入と、上流からの切り替え
3. 上流へ戻す方法 — リポジトリの `doc-ien/RETURN-TO-UPSTREAM.md` に
   手順と検証結果があります

## リポジトリ内の資料

このWikiは、背景と手順を説明するために整備しています。次のファイルの内容が優先されます。

- 変更履歴: `CHANGELOG-ien.md`
- 既知の問題: `doc-ien/KNOWN_ISSUES-ien.md`
- 上流への戻し方: `doc-ien/RETURN-TO-UPSTREAM.md`
- このフォークについて: `CONTRIBUTING-ien.md`

## 関連リポジトリ

- コア: https://github.com/okinjp/friendica
- アドオン: https://github.com/okinjp/friendica-addons
  （`custom_emojis`、`moderation_suite`、`registration_policy`）
- 上流: https://github.com/friendica/friendica

## 相互運用について

ActivityPub の `EmojiReact` として送受信します。
Misskey 系・Fedibird 系・Pleroma/Akkoma 系など、主要な絵文字リアクションを持つ実装との間で送受信できることを、実サーバー同士の連合で確認しています。
詳細は [フォークの違い](Fork-Differences) をご覧ください。確認できていない組み合わせや既知の制限は、既知の問題（`doc-ien/KNOWN_ISSUES-ien.md` の索引）から各 Issue をご覧ください。

クライアントアプリについては、Fedibird / kmyblue の API 仕様に沿って実装しています。不整合や実装漏れがありましたら、ご一報ください。