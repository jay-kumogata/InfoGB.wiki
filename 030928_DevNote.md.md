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

### 2003-11-25

ホームページ(geocities)を更新しました．

- InfoGB: 移植性が高いゲームボーイエミュレータ
  - 更新状況
    - [03/11/25]　Win32用のバイナリ，ソースを公開
  - はじめに
    - InfoGBとは，Win32で動作するゲームボーイエミュレータです
    - あるバザーでゲームボーイを安価で入手したことを記念して，開発しはじめたエミュレータです
  - 新着情報
    - InfoNES v0.5J for Win32::Binary, Source (03/11/25)
  - 注意事項
    - ROMイメージは，各自御用意下さい
    - ROMイメージの入手方法に関する御質問は，御遠慮ください
    - 本ソフトウェアを再配布，転載する際には，事前に御連絡ください
    - 雑誌等に紹介いただく際は，事前に御連絡ください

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

### 2023-11-09

20 years ago, I developed a Gameboy emulator. 
Yesterday, I recompile the source code. 
It works fine, sound is strange a little. 
Development notes with some screen shots is [here](https://github.com/jay-kumogata/InfoGB/wiki/030928_DevNote.md). 

![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/TEST01.png)
![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/TEST02.png)
![](https://github.com/jay-kumogata/InfoGB/blob/master/screenshots/TEST03.png)

以上