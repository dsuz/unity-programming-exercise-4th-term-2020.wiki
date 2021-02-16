# 今回のテーマ

今回のテーマは以下になります。

- 拡張メソッド
- 匿名関数
- 上記の２つを使って DOTween のアニメーションを操作する

# 教材をセットアップする

1. [DOTween の無料版を Asset Store からインポート](https://assetstore.unity.com/packages/tools/animation/dotween-hotween-v2-27676)し、セットアップする
2. [ex3_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-4th-term-2020/raw/master/Unity%20Packages/ex3_exercise.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
3. インポートしたシーン Assets/_4_ex3_DOTween 以下に今回使うアセットがインポートされています

# 参考資料

**拡張メソッド** - 『独習 C#』8.2.9 拡張メソッド

**匿名関数（匿名メソッド）** - 『独習 C#』10.1.4 匿名メソッド

**DOTween** については [こちら](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/wiki/6th-week#dotween-%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88) にある程度まとめてあるが、基本的には検索することになるでしょう。

# 課題

## 課題 1

Cone オブジェクトにアタッチされている ConeController コンポーネントを修正し、以下のように「ダメージを受けた時にライフゲージが徐々に減る」機能を作れ。

![](https://user-images.githubusercontent.com/4126881/108067128-abd86d80-70a3-11eb-8a3b-4e278f481c60.gif)

機能を作るには DOTween.To() メソッドを使う。

## 課題 2

Elevator オブジェクトにアタッチされている ElevatorController コンポーネントを修正し、以下のようなエレベーターの機能を作れ。

![](https://user-images.githubusercontent.com/4126881/108067096-9f541500-70a3-11eb-9ce9-349364e758b5.gif)

エレベーターは以下の仕様とする。

1. エレベーターを動かすスイッチとなっているトリガーにプレイヤーが侵入したら、トリガーを無効にして以下の処理をする
2. m_target の位置まで 1 秒で移動する
3. 移動が完了したら 3 秒間待つ
4. 3 秒間待ったら、3 秒かけて元の位置に戻る
5. 元の位置に戻ったら 3 秒後にトリガーが有効に戻す

以上の機能を DOTween の Sequence 機能を使って実装せよ。