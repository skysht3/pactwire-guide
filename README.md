# Explore PactWire

**異なる通信方式を、共通の信頼モデルで組み合わせる。**

[**ビジュアルガイドを開く**](https://skysht3.github.io/pactwire-guide/)

PactWire は、互いに承認した端末やプログラムをつなぐ汎用 P2P 通信基盤です。直接通信を基本に、接続先を見つける方法と、本文を運ぶ経路を別々に選べます。たとえば Matrix で接続候補を交換し、ファイルは端末間で直接受け取れます。本文の中継には明示的な許可が必要です。

## 何に使えるか

- [接続と配送](https://skysht3.github.io/pactwire-guide/#catalog)　QUIC や TCP/TLS で要求を送り、連続したデータを転送できます。期限の短い通知には、重要なものだけを別経路にも送る方法があります。
- [遠隔操作と通話](https://skysht3.github.io/pactwire-guide/#apps)　画面の閲覧、入力、ファイル転送、音声・映像通話を用途ごとに許可できます。機器の異常を別の信号で検知できるなら、そのときだけ必要な領域を画像にできます。
- [更新と再開](https://skysht3.github.io/pactwire-guide/#mix)　手元にある旧版の区画を新版の目次と照合し、足りない区画を取得できます。必要な部分だけを先に検証して読むこともできます。
- [エージェントやサービスへの依頼](https://skysht3.github.io/pactwire-guide/#jobs)　長い処理を依頼した後に接続を閉じ、再接続して結果の先頭を確認できます。全文が必要なら、検証済みの部分を使って続きを取得できます。

通常の要求・応答だけでも利用できます。複数の機能を組み合わせるときは、両端の対応、許可、保持しているデータが選択の条件になります。[実測例](https://skysht3.github.io/pactwire-guide/#results)では、通信量が減る例に加え、接続を新しく開くと時間が余計にかかる例も紹介しています。

## 開発と検証の範囲

Linux を中心に開発・検証しています。Windows と macOS では、操作する側とされる側で利用できる機能が異なります。基盤の API、コマンドライン、[実験用チャット](https://skysht3.github.io/pactwire-guide/#chat)で使える機能にも違いがあります。

[対応環境と制約](https://skysht3.github.io/pactwire-guide/#limits) ｜ [利用場面と応用の展望](https://skysht3.github.io/pactwire-guide/#next)

## このリポジトリについて

ここでは PactWire の公開ガイドを配信しています。[ガイド本体](./index.html)は図やスタイルを含む単一の HTML ファイルです。製品のソースコードやバイナリは配布していません。

表示や記載内容については [Issues](https://github.com/skysht3/pactwire-guide/issues) へ、セキュリティ上の問題は [GitHub の非公開脆弱性報告](https://github.com/skysht3/pactwire-guide/security/advisories/new) へお寄せください。
