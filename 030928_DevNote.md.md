## ゲームボーイエミュレータ開発記

### 2003-09-28

開発を開始しました．

### 2003-11-24

v0.5Jをリリースしました．
更新内容を以下に示します．

- 初期リリース
  - Win32: ウェイトコードの実装
  - Win32: サウンドコード(DirectSoundを利用)を実装
  - Win32: ソースコードをCからC++に変更
  - Win32: 関数名等を修正
  - Win32: バージョン表示を修正
  - Win32: 著作権表示を修正
  - Win32: ウィンドウ上のアイコン表示を修正
  - Win32: アイコン表示を修正
  - Win32: ファイル選択機能を追加
  - Win32: ドラッグ＆ドロップ機能を追加
  - Win32: Win32に依存した関数群を実装
  - Win32: GBE v0.4.8をVC++6.0に移植

### 2023-11-07

昨日夜，昔作ったGameBoyエミュレータを再コンパイルしてみました．
当時，Amiga向けの実装から機種依存部を取り除いて，Win32コードを書いたんだと思います．
よく覚えていません．
Cygwin(Mingw)のGCC向けのMakefileを書いたので，どこかでGitHubに上げておきます．

### 2023-11-08

20年位前に作っていたエミュレータのスクリーンショットです．
Amiga PowerPC向けの実装（GBE）を，Win32に移植したものです．
週末に，Win32のコードを実装していた頃が懐かしいです．

![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/RPN01.png)
![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/SOUND01.png)
![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/SPACE01.png)
![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/SPRITE01.png)

以上