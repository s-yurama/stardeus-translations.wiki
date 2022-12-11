# Tips

## VSCodeでファイル比較

Englishのファイルとバージョンが変わった項目などを確認したい場合に。

1. 比較したいファイルを２つドラッグアンドドロップなどで読み込んでください
2. 画面左上の文書が２枚重なっているようなアイコンをクリックしてください
3. 開いているファイルから比較したいファイルをCtrlキーを押しながら選択してください
4. 右クリックして表示される操作一覧から```Select Compare```を選択してください。

## Windowsでシムリンク

Stardeus本体のディレクトリから、チェックアウトした翻訳CSVにシムリンクし、<br>
作業中のファイルを直で見に行くように出来ます。<br>
いちいちコピーするのが面倒な場合に。<br>
<br>
★シムリンク作成に使用するコマンド<br>
```mklink リンク名 リンク先フルパス```<br>

1. 管理者権限でコマンドプロンプトを起動
2. ```mklink "C:\\Program Files (x86)\\Steam\\steamapps\\common\\Stardeus\\Stardeus_Data\\StreamingAssets\\Mods\\Core\\Translations\\Japanese(dev).csv" "C:\\dev\\dev_spajus\\stardeus-translations\\Translations\\Japanese.csv"``` などとして、リンク作成

※Japanese.csvは既に本体に収容されているため、開発用のシムリンク時は(dev)とつけるなどして読み込めるように名前を変えておく必要があります。
※steamのインストール先のドライブやパスを変更している場合は読み替えてください。
