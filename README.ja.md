# KPad

[English](README.md) | 日本語

テンキーの 1〜9 に音声ファイルを割り当て、キーを押すとその音を鳴らす Windows 用のツール。

バージョン: Prototype 0.00（プレリリース）

## 概要

- パッドはテンキーと同じ並び（上から 7 8 9 / 4 5 6 / 1 2 3）の 3×3
- キーを押した瞬間に、割り当てた音を頭から鳴らす
- パッドを左クリックしても鳴らせる
- 通常の Windows アプリケーションとして、キーを押してから音が出るまでの遅れができるだけ小さくなるように作っている（ASIO などの専用のドライバは使わない）

## 機能

- **割り当て:** 音声ファイルをパッドにドロップする。または、パッドを右クリックして「ファイルを割り当て...」を選ぶ
- **対応ファイル:** WAV、FLAC、MP3、m4a、MP4、AAC、WMA、AIFF（.aiff / .aif）。モノラルとステレオ
- **再生モード:** ループ、再生長、キーを離すと止まる、音量・パン、再生速度（パッドごとに設定可能）
- **NumLock:** NumLock ON / OFF のどちらの状態で鳴らすか選択可能（既定は ON）
- **非アクティブでも鳴らす:** KPad がアクティブでないときもテンキーで鳴らせる（既定は OFF）
- **最前面表示:** F12 で切り替える（既定は OFF）
- **キット:** 音声ファイルの割り当て状態と再生モードは、キットファイル（default.kpkit）に保存する
- **多重起動:** KPad は 1 つだけ起動できる
- **表示言語:** 日本語、英語。言語ファイルの追加も可能

## 動作環境

- Windows 10 / 11（64 bit）
- .NET 10 Desktop Runtime（x64）が必要（入れ方は「入手と起動」を参照）

## 入手と起動

1. .NET 10 Desktop Runtime が入っていなければ入れる
2. [Releases](../../releases) から zip ファイルをダウンロードする
3. KPad 用のフォルダを作成して展開する（例: `C:\Bin\KPad\`）。ほかのツールと同じフォルダには入れないこと
4. `KPad.exe` を起動する

- `samples` フォルダに、サンプルの音声（ドラムセット 9 音、WAV）が入っている
- 設定は `KPad.exe` と同じフォルダの `settings.json` に、割り当ては `default.kpkit` に保存される
- 削除は、展開したフォルダを削除する

### .NET 10 Desktop Runtime の入れ方

1. `KPad.exe` を起動する。.NET 10 Desktop Runtime が入っていないときは「You must install .NET Desktop Runtime to run this application.」と表示される
2. 「Download it now」を押す。ブラウザで Microsoft のダウンロードのページが開き、インストーラーのダウンロードが始まる。始まらないときは、そのページの「こちらをクリックして手動でダウンロードしてください」を押す
3. ダウンロードしたファイル（`windowsdesktop-runtime-10.0.x-win-x64.exe`）を開き、［インストール］を押す（管理者の許可を求められる）
4. 「インストールが正常に完了しました」と表示されたら［閉じる］を押し、`KPad.exe` をもう一度起動する。Windows の再起動は要らない

参考: .NET 10 Desktop Runtime は、Microsoft のページから先に入れておくこともできる（https://dotnet.microsoft.com/download/dotnet/10.0/runtime/desktop 。Windows の x64 のインストーラーを選ぶ）。

## フォルダの構成

| ファイル・フォルダ | 内容 |
| --- | --- |
| KPad.exe | 本体 |
| language\language.en.json | 言語ファイル（英語） |
| samples\ | サンプルの音声（ドラムセット 9 音、WAV） |
| settings.json | 設定（終了時に作られる） |
| default.kpkit | キット（パッドの割り当てと再生モード。終了時に作られる） |
| KPad_日付_時刻.log | ログファイル（ログウィンドウを ON にしたとき） |
| LICENSE.txt | KPad のライセンス |
| THIRD-PARTY-NOTICES.txt | 使っているライブラリのライセンス |

## 使い方

1. 音声ファイルをパッドにドロップする
2. テンキーの 1〜9 を押す（NumLock ON のとき）

## 主なキー操作

| キー | 操作 |
| --- | --- |
| T1〜T9 | 割り当てた音を頭から鳴らす |
| F1 | 全再生停止 |
| F11 | マウスクリックで鳴らすの ON / OFF（既定は ON） |
| F12 | 最前面表示の ON / OFF |
| SPACE+左ドラッグ | ウィンドウを移動 |
| 右クリック | メニューを表示 |
| Ctrl+0 | ウィンドウを既定の大きさに戻す |
| Alt+0 | ウィンドウを既定の大きさに戻し、モニタの中央に表示する |
| Shift+Esc | 終了 |

T1〜T9 はテンキーの 1〜9。
基本の操作は[クイックガイド](docs/quickstart.ja.md)、すべての操作は[操作説明書](docs/manual.ja.md)を参照。

## 注意事項

- 「非アクティブでも鳴らす」を ON にすると、ほかのアプリでテンキー入力ができなくなる場合がある
- 重ねて鳴らした音の音量が大きすぎると、音が割れることがある
- パッドに割り当てる音声ファイルの大きさに制限はないが、各パッドの再生長は、最大 3600 秒
- Bluetooth などの無線接続のヘッドホン・マウスなどは、機器側の遅れが加わる
- キットファイル（`default.kpkit`）をほかの PC に移すと、ファイルが見つからないことがある

## 不具合の報告

GitHub の [Issues](../../issues)、または X (https://x.com/shimase) で受け付ける。報告のときは、About に表示される版と、ログウィンドウを ON にして記録したログファイル（`KPad_日付_時刻.log`）を添えてほしい。ログにはファイルのパスやデバイス名が含まれるので、貼る前に内容を確かめること。

## ドキュメント

- [クイックガイド](docs/quickstart.ja.md): 基本の操作
- [操作説明書（詳細版）](docs/manual.ja.md): すべての操作
- [リリースノート](RELEASES.ja.md)

## ライセンス

MIT License（[LICENSE.txt](LICENSE.txt)）

ソースコードは v1.00 で公開予定。

使用ライブラリ:

| ライブラリ | バージョン | ライセンス |
| --- | --- | --- |
| [NAudio](https://github.com/naudio/NAudio) | 2.2.1 | MIT License |

ライブラリのライセンスの全文は [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) にある。

---

<p align="center">Copyright (c) 2026 UG.</p>
