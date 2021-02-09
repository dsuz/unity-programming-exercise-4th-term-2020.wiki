# 今回のテーマ

今回のテーマは以下になります。

- ファイル入出力
- JSON

# 教材をセットアップする

1. 今回の教材では以下のアセットを使っているので、プロジェクトに入っていなければ追加する
   - 3D モデルのアセット [Lowpoly ninja](https://assetstore.unity.com/packages/3d/characters/humanoids/lowpoly-ninja-157942) 
   - フォントのアセット [Free Pixel Font - Thaleah](https://assetstore.unity.com/packages/2d/fonts/free-pixel-font-thaleah-140059)
2. [ex1_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-4th-term-2020/raw/master/Unity%20Packages/ex1_exercise.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
3. インポートしたシーン Assets/_4_ex1_FileIO 以下に今回のアセットがインポートされています

# 参照と用語

ファイル入出力については『独習 C#』- 「5.4 ファイルの操作」を参照してください。ただし以下の用語は "Unity として" 重要です。

- Application.persistentDataPath

JSON については、以下の用語が重要です。

- JSON
- JsonUtility
- シリアライズ
- 逆シリアライズ

# 課題

## 課題 1

FileIOController.Save() では「上書きモード」でファイルに書き込んでいる。これを「追記モード」で書き込むようにコードを修正せよ。

## 課題 2

FileIOController.Load() に「読み込むべきファイルが存在しない場合」の例外処理を追記せよ。

## 課題 3

自分でクラスを作り、そのクラスのインスタンスを JSON にシリアライズして **テキストファイル** に保存せよ。

また、テキストファイルから JSON を読み込み、インスタンスに逆シリアライズしてプログラムで処理せよ。

※）テキストファイルに保存した JSON のデータを書き変えてから読み込み、**書き変えたデータを逆シリアライズしたことがわかるような処理をする** こと。