# Explore PactWire

PactWire は、互いに承認した端末やプログラムをつなぐ汎用 P2P 通信基盤です。相手を探す方法と、本文を運ぶ経路を別々に選べます。たとえば Matrix で接続候補を交換し、ファイルは端末間で直接受け取れます。本文を中継するには双方の許可が必要です。

**[図で見る PactWire](https://skysht3.github.io/pactwire-guide/)**　[接続と認可](https://skysht3.github.io/pactwire-guide/#trust) · [通信技術一覧](https://skysht3.github.io/pactwire-guide/#catalog) · [用途と対応環境](https://skysht3.github.io/pactwire-guide/#apps)

## どの処理を省けるか

| 利用場面 | 組み合わせ | 省ける処理と条件 |
| --- | --- | --- |
| [配布物を更新する](https://skysht3.github.io/pactwire-guide/#update) | Bao と手元の旧版 | 新版の目次にある ID と一致する旧版の区画を再利用。不足分だけを取得・検証 |
| [機器を見守る](https://skysht3.github.io/pactwire-guide/#observe) | 事象の検知と MoQ 配信 | センサーで異常を検知できれば、そのときだけ計器の領域を画像化 |
| [解析結果を読む](https://skysht3.github.io/pactwire-guide/#jobs) | 実行管理と検証付き取得 | 受理後は接続を閉じ、後で再接続。先頭だけで判断できれば残りの転送は不要 |
| [通知を届ける](https://skysht3.github.io/pactwire-guide/#delivery) | QUIC DATAGRAM と条件付き複製 | 期限や経路の状態に応じて重要な通知だけを別の接続にも送信 |
| [通話しながら配信する](https://skysht3.github.io/pactwire-guide/#sharing) | RTC と MoQ | 音源の読み出しと PCMU 符号化を共有。通話と配信の許可・停止は個別に管理 |

[4 例の実測比較](https://skysht3.github.io/pactwire-guide/#examples)では、削減できた通信量や処理時間と、全体を一度に取得する方が有利な条件、専用接続を新設すると時間がかかる例を確認できます。

## 利用と検証の範囲

- 短い照会には要求・応答だけを使えます。連続転送、画面共有、入力、通話などを組み合わせるには、両端の対応と用途ごとの許可が必要です。
- [遠隔操作とファイル転送](https://skysht3.github.io/pactwire-guide/#apps)の対応範囲は、OS とホスト・クライアントの役割で変わります。[主な検証環境は Linux](https://skysht3.github.io/pactwire-guide/#limits) です。
- 基盤の API で利用する機能と、コマンドラインや[実験用チャット](https://skysht3.github.io/pactwire-guide/#chat)から選べる機能は異なります。[利用場面と応用の展望](https://skysht3.github.io/pactwire-guide/#next)には、専用アプリや運用が必要な構想も含みます。

## このリポジトリについて

ここでは PactWire の公開ガイドを配信しています。[ガイド本体](./index.html)は図やスタイルを含む単一の HTML ファイルです。製品のソースコードやバイナリは配布していません。

表示や記載内容については [Issues](https://github.com/skysht3/pactwire-guide/issues) へ、セキュリティ上の問題は [GitHub の非公開脆弱性報告](https://github.com/skysht3/pactwire-guide/security/advisories/new) へお寄せください。
