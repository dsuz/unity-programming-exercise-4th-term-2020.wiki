# 今回のテーマ

今回のテーマは以下になります。

- プログラミングにより機能を追加する

# 教材をセットアップする

以下の手順で学習用の教材を準備します。

1. 3D モデルのアセット [Lowpoly ninja](https://assetstore.unity.com/packages/3d/characters/humanoids/lowpoly-ninja-157942) をインポートする
2. [3rd_week_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-4th-term-2020/raw/master/Unity%20Packages/3rd_week_exercise.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
   - 必要なパッケージは適宜インストールしてください
3. インポートしたシーン Assets/_4-3_Exercise/4-3 Exercise を開いて実行し、キャラクターを動かせることを確認する

# 課題 1.

以下の動画のように、キャラクターが「２段ジャンプ」できるようにプログラムを修正せよ。

![](https://user-images.githubusercontent.com/4126881/102695211-297d2a00-4269-11eb-967f-3d560ffaa7e6.gif)

- 修正が必要なスクリプトは PlayerController.cs のみである
- PlayerController のメンバ変数 m_maxJumpCount, m_jumpCount を使うこと
- m_jumpCount は着地するとリセットされ、ジャンプする度に 1 が加算されるように使う



# 課題 2.

シーン内の "EnemyGenerator" オブジェクトを Active にすると、敵が出現する。手裏剣を当てると敵は消滅するが、手裏剣はプレイヤーの前方に発射されるため、狙いをつけるのが難しくプレイが快適ではない。

この問題を解決するために、以下の動画のように敵をロックオンして、ロックオンした敵に向かって手裏剣を投げるようにプログラムを修正せよ。

![](https://user-images.githubusercontent.com/4126881/102695215-2eda7480-4269-11eb-8be4-2ba0accdb65d.gif)

- 修正が必要なスクリプトは PlayerController.cs のみである
- EnemyDetector コンポーネントによりロックオンは行われているので、そちらに手裏剣を投げるように修正すればよい