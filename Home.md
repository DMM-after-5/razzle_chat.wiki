# チャットアプリ「razzle_chat」開発用Wiki

## 概要
- 使用用途によってレイアウトが変更できるチャットアプリ

## プロジェクトのポイント
- Action Cableを使用してリアルタイム通信を実現する
- Viewをログイン前とログイン後の２つだけにする
- ルーティングをログイン前とログイン後で切り替える
- hamlを使ってViewを記述する

## 設計書
- [ER図](https://drive.google.com/file/d/1NZ9rUX2TU2TEmEI2E4puNCUFK5gjNYv5/view?usp=sharing)
- [テーブル定義書](https://docs.google.com/spreadsheets/d/1YpLdVCGanWu7K0yFnavWCCV3QCJmoQkr7--LO3G9LRs/edit?usp=sharing)
- [アプリケーション詳細設計書](https://docs.google.com/spreadsheets/d/1I9pwXBayA7WsCl6ZUcHd6dc1h8l24gXP2l67nj00ujc/edit?usp=sharing)


## 導入ツール

Gem：
- [x] [Rubocop](https://qiita.com/mr0216/items/38465a8bd0210c1eeb4c)：Rubyのコードチェック
- [x] [bullet](https://techtechmedia.com/nplusone_query-bullet-rails/)：N+1問題をアラート表示
- [x] [dotenv-rails](https://pikawaka.com/rails/dotenv-rails)：環境変数
- [x] kaminari：[無限スクロール](https://qiita.com/gyu_outputs/items/a4624b03939831831f81)用
- [x] [haml-rails](https://pikawaka.com/rails/haml)：Viewの開発効率向上
- [x] erb2haml：erbからhamlへ変換
- [x] RSpec：テスト用
- [x] enum_help：ステータスを扱うようになるかもしれないので一応入れた。
- [x] image_processing：画像処理（サイズ変更）するためのGem

yarn：
- [x] Bootstrap：レイアウトの開発効率向上
- [x] [ngrok](https://senrenseyo.com/20211116/rails6-cloud9-ngrok/)：お互いのチャット画面をリアルタイムで確認

その他：
- [x] Active Storage(Rails)：画像を扱えるようにする
- [ ] Action Cable(Rails)：Rails標準の双方向通信機能。チャット画面に使用。
- [ ] ngrok（Cloud 9）：IPアドレスを作って同時ログインできるようにする。チャット画面の挙動を確認するために使用