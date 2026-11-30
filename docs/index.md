---
title: ホーム
nav_order: 1
---

# Sabera App SDK

SABERAグラスと通信するアプリを作るための SDK。Android / iOS で同じ API を使う。

## SABERAグラスのスペック

アプリ開発に関わるハードウェアの要点。

| 項目 | 値 |
|---|---|
| ディスプレイ（パネル解像度） | 640 × 480 ピクセル、右目単眼 |
| 通信 | Bluetooth Low Energy 5.3 |
| マイク | 2個。PCM16 / 16kHz モノラル |
| タッチセンサー | 1つ。タップ・ダブルタップ・長押し |
| IMU | 6DoF |
| カメラ / スピーカー | なし |

## できること

- 用意済みのページ（テレプロンプター・翻訳・AI アシスタント・ナビなど）にテキストを流す
- [自由配置キャンバス](pages/canvas.md)（576 × 360 ピクセル）にテキストと画像を座標指定で置く
- タッチ操作・マイク音声・IMU を受け取ってアプリ側で処理する

## ドキュメント

- [Getting Started](getting-started.md) — セットアップと基本的な使い方
- [ページごとの使い方](pages/) — グラスに用意された画面ごとの呼び出しフロー
- [API リファレンス](api/) — 公開 API の一覧
- [Bluetooth コマンドリスト](bluetooth-commands.md) — コマンドID・パケット形式・対応API
- [更新履歴](api-history.md) — リファレンスとSDKの更新履歴
- [サードパーティ表記](third-party-notices.md) — SDKで利用しているサードパーティ

## サンプル

| サンプル | プラットフォーム |
| --- | --- |
| [Flutter](https://github.com/jig-SABERA/sabera-sdk-samples/tree/main/samples/flutter) | Android / iOS |
| [KMP](https://github.com/jig-SABERA/sabera-sdk-samples/tree/main/samples/kmp) | Android / iOS |

Sabera App SDK を使った作品やサンプルを GitHub で公開するときは、リポジトリの `Topics` に [`sabera`](https://github.com/topics/sabera) を追加してください。
