# 今回のテーマ

今回のテーマは以下になります。

- Interface の継承、および関数の実装を使ったゲームプログラミング

# 参考資料

- 独習 C# - 8.3.3 インターフェイス

# 教材をセットアップする

1. [6th_week_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-4th-term-2020/raw/master/Unity%20Packages/6th_week_exercise.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
   - 必要なパッケージは適宜インストールしてください
2. インポートしたシーン Assets/_4_6_Interface/CardDeck を開いて実行する
   - カードをドラッグして動かせて、リセットボタンで元の位置に戻せれば問題ありません

# 課題

以下の説明では、画面の各部分を以下のように **テーブル・デッキ・カード** と呼ぶ。

![](https://user-images.githubusercontent.com/4126881/106385265-c5768580-6412-11eb-89e7-82536d95f426.png)

Unity の <u>**EventSystem（名前空間 UnityEngine.EventSystems）にあるインターフェイスを利用して**</u>、以下の課題 1~3 を解決せよ。なお、UnityEngine.EventSystems 以下にあるインターフェイスの一覧は [Unity のマニュアル](https://docs.unity3d.com/ja/2018.4/ScriptReference/EventSystems.IBeginDragHandler.html) に載っている。左パネルにあるツリー上の目次 (ToC, Table of Contents) から見ることができる。

## 課題 1

最初の状態では以下のようにカードをドラッグするとどこにでも置くことができる。

![](https://user-images.githubusercontent.com/4126881/106385400-8563d280-6413-11eb-8180-f92fde270b0c.gif)

これを修正して、以下のように「デッキの上にカードをドロップしたらカードを並べる」機能を作れ。

![](https://user-images.githubusercontent.com/4126881/106385436-a6c4be80-6413-11eb-9762-ee9b40778b9b.gif)

なお、カードの整列には LayoutGroup (Horizontal LayoutGroup) コンポーネントを使う。

## 課題 2

現状のままでは、以下のように「後からドラッグしたカードが後ろに回ってしまう」という問題が起きる。

![](https://user-images.githubusercontent.com/4126881/106385513-028f4780-6414-11eb-9db7-f4ac098b6ccf.gif)

これを以下のように「ドラッグしているカードが常に前面に表示される」ように修正せよ。

![](https://user-images.githubusercontent.com/4126881/106385518-06bb6500-6414-11eb-8b1a-4171817418c6.gif)

## 課題 3

（この課題を解決すると、課題２の挙動を見ることができなくなることに注意せよ。できればコードを修正せずに設定を変更するだけで、この課題で作る機能の有効・無効を切り替えられるように作れ）

以下のように、「デッキ以外の場所でドロップしたら元のデッキに戻る」ように動作を変更せよ。

![](https://user-images.githubusercontent.com/4126881/106385564-4b470080-6414-11eb-8aad-0558ef0b07d5.gif)