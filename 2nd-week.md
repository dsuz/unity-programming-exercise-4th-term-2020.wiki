# 今回のテーマ

今回のテーマは以下になります。

- 値型と参照型
- out キーワードを使った関数呼び出し

# 参考資料

- 『独習 C#』
  - 2.2.1 データ型の分類 - 値型、参照型 
  - 3.2.1 値型／参照型による代入
  - 7.6.6 出力引数（out キーワード）
- [in／out／refパラメーター修飾子の違いとは？［C#］](https://www.atmarkit.co.jp/ait/articles/1804/25/news021.html)

# 教材をセットアップする

以下の手順で学習用の教材を準備します。

1. [2nd_week_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-4th-term-2020/raw/master/Unity%20Packages/2nd_week_exercise.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
   - 必要なパッケージは適宜インストールしてください
2. インポートしたシーン Assets/_4-2_Reference/4-2 Reference を開いて実行し、画面上をクリックしたりボタンをクリックして Console に出力があることを確認する

# 課題

1. 以下を行って、「配列」が値をコピーするのか、参照をコピーするのかを調べよ
   1. シーン "4-2 Reference" の Button を一つ複製する
   2. Reference.cs に関数 Exercise01() を追加で定義する
   3. 複製した Button から Exercise01() を呼ぶように設定する
   4. Exercise01() の中で以下を行う
      - int[] arrayA を適当に初期化せよ（例: { 1, 2, 3, 4, 5 }）
      - arrayA を arrayB に代入せよ（arrayB も int[] であること）
      - arrayB の要素をいくつか別の要素に置き変えよ（例: 3 を 0 に置き換える）
      - arrayA, arrayB の要素を全て出力し、配列が値型か参照型か検討せよ
      - arrayB に別の配列を代入せよ（例: new int[] { 101, 102, 103 } を代入する
      - arrayA, arrayB の要素を全て出力し、配列が値型か参照型か検討せよ
2. Function07 を参考に float.TryParse() 関数を使うコードを書け
3. シーン "4-2 Reference" では Plane を左クリックすると各 Plane の Pivot に RedCube オブジェクトが移動するが、これに「右クリックしたらクリックした位置に RedCube オブジェクトが移動する」機能を追加せよ
   - Reference.Update() を修正して実現すること
   - Ray がコライダーに当たった座標は [RaycastHit.point プロパティ](https://docs.unity3d.com/ja/2019.4/ScriptReference/RaycastHit-point.html) (Vector3) に格納されている
4. シーン "Exercise4-2" を開き、挙動を以下のように修正せよ
   - ![](https://user-images.githubusercontent.com/4126881/101989537-5d45d600-3ce4-11eb-8da8-0f5d7d8b183c.gif)
   - 砲台から出ている赤いレーザーが障害物に当たったら遮断され、突き抜けないように修正せよ
   - 左クリックした時の爆発が「レーザーと障害物が当たった座標」で起こるように修正せよ
   - Tank オブジェクトにアタッチされている TankController4_2 スクリプトコンポーネントのみを修正すること
   - ヒントは TankController4_2 のコメントを参照すること

# その他

out キーワードを使う場面は Physics.RayCast(), LineCast(), BoxCast(), BoxCastAll(), SphereCast() 等のレイキャスト系関数、int.TryParse() 等の TryParse() でよく使う。

他には [TryGetComponent](https://www.google.com/search?q=TryGetComponent) という関数もあります。