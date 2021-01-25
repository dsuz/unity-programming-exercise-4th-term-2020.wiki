# 今回のテーマ

今回のテーマは以下になります。

- ゲームでよくある以下の機能を追加する
  - 敵を倒したらスコアを追加する
  - 敵が一回攻撃しても倒されないようにする（敵にライフを持たせ、攻撃したらライフを減らす）

# 課題 1

[[3rd week]] で作業したゲームに対して、以下の機能を追加せよ。

- 画面にスコアを表示し、敵を倒したらスコアが増える
- 敵キャラクターに生命力 (life) の変数を持たせ、攻撃したら life を減らし、life が 0 になったら敵を消す

上の課題ができたら、以下の機能を追加せよ。

敵にライフゲージを持たせる。ライフゲージは攻撃するまでは表示しない。攻撃が当たった時、ライフが残っていたらライフの残量を表すライフゲージを敵キャラクターの頭上に表示する。ライフゲージが減る時、滑らかにアニメーションさせながら減らせるとなおよい。

参考: [unity hp ゲージ](https://www.google.com/search?q=unity+hp+%E3%82%B2%E3%83%BC%E3%82%B8), ["dotween" HP ゲージ](https://www.google.com/search?q=%22dotween%22+HP+%E3%82%B2%E3%83%BC%E3%82%B8)

# 課題 2

1. [5th_week_exercise.zip](https://github.com/dsuz/unity-programming-exercise-4th-term-2020/raw/master/Visual%20Studio%20Projects/5th_week_exercise.zip) をダウンロードして展開し、.sln ファイルを Visual Studio 2019 で開く
2. プログラム内に課題の内容が書いてあるので、その問題文に沿ってプログラムを完成させよ
   - Exercise43, Exercise44 関数のコメントが問題文となります