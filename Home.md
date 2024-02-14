# やること
## 優先度： high
- エラー解消
- 動作テスト
- おにぎり計算のタイミングについて検討
- コピーライト付ける
- 利用規約とかのヘッダーにホームに戻るリンクを掲載
- 利用規約・プラポリを下部にレイアウト調整
- vercel の staging 環境を整備
- vercel の URL を`shika_toolz/onigiriCalc/`に変える

## 優先度： middle
- 導入
  - [コミットリンター](https://commitlint.js.org/#/)
  - jest
  - hskey
- その他
  - readme 編集
  - React Dev Tool を入れて使ってみる
  - DeepL でショートカットで英単語検索できるようにする
- 追加開発
  - PC 版対応
  - おにぎり表を作る
- リファクタリング等
  - コンポーネントの読み込みを図解
  - 名前をもっと分かりやすいように変更
  - 関数細かく分けて役割を明確に分離
  - type 宣言をまとめて外に出す
- テスト
  - storybook
  - jest
  - テストカバレッジで見える化する
  - テストの明文化（目的などなど）

## 優先度： low
- Figma で UI 作って、カラーなりフォントなりスペースをコレクション管理
- カラーパレットを作る
  - [「Ameba」15年の負債を払拭するカラーパレットのメソッド](https://developers.cyberagent.co.jp/blog/archives/26754/)
- デザイントークン
- Figma と storybook を連携
- アクセシビリティの規定を決めて適用
- [アクセシビリティチェック](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd)
  - [使い方](https://a11y-guidelines.freee.co.jp/explanations/axe.html)
- zenn に記事を公開
- サスペンスコンポーネントを導入検討
  - ローディングなどなど

# wiki とかとか
- [コンポーネント設計](https://github.com/chika-create/onigiri-calc/wiki/%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E8%A8%AD%E8%A8%88)
- [フロントエンドのコンポーネント設計に立ち向かう](https://qiita.com/seya/items/8814e905693f00cdade2)
  - ３回出てきたらコンポーネント化
  - 単一責任の原則になっているか、疎結合になっているか改めて確認
- [コミットメッセージ規則](https://github.com/chika-create/onigiri-calc/wiki/%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E8%A6%8F%E5%89%87)

# 参考資料とか

## デザインシステム
- [spindle（ameba）](https://spindle.ameba.design/)
- [デジタル庁](https://www.digital.go.jp/policies/servicedesign/designsystem)
- [smartHRデザインシステム](https://smarthr.design/)
- [Figma によるデザインシステム入門](https://zenn.dev/ignorant_kenji/books/introduction-to-design-systems)

## その他
- [良いコードとは何か](https://speakerdeck.com/moriatsushi/liang-ikodotohahe-ka-enziniaxin-zu-yan-xiu-suraidogong-kai)
- [リファクタリングについて](https://github.com/arinomurakumo/circle-reading-refactoring/blob/fe785055ed10cd6f6218e48d419da604fb7941cc/src/episode-2/README.md)



タイポを指摘してくれるプラグイン入れる
ヘルパー関数はlibディレクトリに入れる

src/hooks/カスタムフック入る
src/lib/ヘルパー関数
src/util/汎用性の特に高いコード

default exportはつけない方がいい

[favicon作成について](https://sdesignlabo.com/web/favicon/#%E3%83%9E%E3%83%AB%E3%83%81%E3%82%A2%E3%82%A4%E3%82%B3%E3%83%B3ico%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)

ご利用は自己責任で、とフッターに明記する

静的でいいのでおにぎり表を作成する
{…props}

propsのチャレンジ問題をやる

[デザインシステムの比較的なサイト](https://designsystems.surf/)

アニメーションの参考
https://www.ga-tech.co.jp/recruit/newgraduate/
https://i-couleur.co.jp/recruit/
https://recruit.openhouse-group.com/new-graduate/
https://www.mizuho-fg.co.jp/saiyou/index.html
https://recruit.kokuyo.co.jp/

新しくUI設計する時に考えること
- OOUI

git grep "検索ワード" | cut -f1 -d ':' | sort | uniq -c

これインストールする
https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker