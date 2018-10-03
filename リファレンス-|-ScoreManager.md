namespace score
## class ScoreManager 
譜面ファイルから音楽ゲームで使うノーツ情報を構築します

### ::ScoreManager()
コンストラクタ

### ::ScoreManager(const std::string &file, Difficulty difficulty)
コンストラクタ  
譜面を読み込んで構築  
**引数**  
`file` 譜面ファイルへのパス  
`difficulty` 読み込む難易度  

### ::create(const std::string &file, Difficulty difficulty)
譜面を読み込む  
**引数**  
`file` 譜面ファイルへのパス  
`difficulty` 読み込む難易度  
**戻り値**  
[`Error<ScoreManager::State>`](https://github.com/shirry0129/MusicGame/wiki/%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-%7C-Error)のインスタンス

### ::recreate()
現在読み込んだ譜面を解放して， 読み込みし直す  
**戻り値**  
[`Error<ScoreManager::State>`](https://github.com/shirry0129/MusicGame/wiki/%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-%7C-Error)のインスタンス  
**備考**  
譜面を読み込んでいない状態で，この関数を呼び出すと必ず`false`を返します

### ::clear()
現在読み込んでいる譜面を解放する

### ::getNumofBars()
読み込んだ譜面の小節数を返す  
**戻り値**  
小節数(DAWの表記に従って，1から始まる整数値)  
**備考**  
譜面を読み込んでいない状態で，この関数を呼び出すと`0`を返します．  
譜面の小節数は，最終ノーツの終点がある小節で判断されます．

### ::getNumofHolds()
読み込んだ譜面の長押しノーツの数を返す  
**戻り値**  
長押しノーツ数  
**備考**  
譜面を読み込んでいない状態で，この関数を呼び出すと`0`を返します

### ::getNumofHits()
読み込んだ譜面の単押しノーツ数を返す  
**戻り値**  
単押しノーツ数  
**備考**  
譜面を読み込んでいない状態で，この関数を呼び出すと`0`を返します

### ::getNumofNotes()
読み込んだ譜面の総ノーツ数を返す  
**戻り値**  
総ノーツ数  
**備考**  
譜面を読み込んでいない状態で，この関数を呼び出すと`0`を返します

### ::getNumofLaneNotes(int laneNum)
指定したレーンに存在するノーツ数を返す  
**引数**  
`laneNum` レーンの番号  
**備考**  
譜面を読み込んでいない状態で，この関数を呼び出すと`0`を返します  
存在しないレーン番号を指定した場合は`0`を返します

### ::getTempo()  
読み込んだ譜面のテンポチェンジイベントを返す  
**戻り値**  
`const std::vector<Tempo>&`

### ::getTempo(double sec)
指定したタイミングでのテンポ(BPM)を返す  
**引数**  
`sec` 1小節目の頭からの経過時間  
**戻り値**  
テンポ値  
**備考**   
譜面を読み込んでいない状態で，この関数を呼び出すと`0.0f`を返します

### ::getBeat()
読み込んだ譜面の拍子チェンジイベントを返す  
**戻り値**  
`const std::vector<Beat>&`

### ::getBeat(double sec)
指定したタイミングでの拍子を返す  
**引数**  
`sec` 1小節目の頭からの経過時間  
**戻り値**  
`math::Fraction` 拍子  
**備考**   
譜面を読み込んでいない状態で，この関数を呼び出すと`math::Fraction(0)`を返します

### ::getBar()
読み込んだ譜面の小節チェンジイベントを返す  
**戻り値**  
`const std::vector<Bar>&`  
**備考**   
最後のノーツがある小節数(`::getNumofBars()`の戻り値と同じ)までのチェンジイベントを返します

### ::getBar(double sec)
指定したタイミングでの小節数を返す  
**引数**  
`sec` 1小節目の頭からの経過時間  
**戻り値**  
小節数(DAWの表記に従って1から始まる整数値)  
**備考**   
譜面を読み込んでいない状態で，この関数を呼び出すと`0`を返します

### ::getHeader() 
読み込んだ譜面のヘッダー情報(タイトルやアーティストなど)を返す  
**戻り値**  
`const ScoreManager::Header&` ヘッダー情報が格納された構造体  

### ::getNotes()
読み込んだ譜面のノーツ情報を取得する  
**戻り値**  
`const std::vector<Note> &`  

>#### struct Note
>ノーツの情報を保持する構造体です  
>
>`const NoteType type;` ノーツの種類  
>`const int lane` レーンの位置 (一番左が0, 一番右が3)  
>`const int index` その譜面中でのノーツの通し番号 (`std::vector`の要素番号と同じ)  
>`const int indexInLane` レーン内のノーツの通し番号  
>`const NoteTime t_beg` ノーツの始点のタイミング  
>`const NoteTime t_end` ノーツの終点のタイミング (単押しノーツのときは`t_beg`と同じ値になります)  
>
>#### struct NoteTime
>ノーツのタイミングを表す構造体です  
>
>`const int bar` 小節数  
>`const double sec`  秒単位でのタイミング(1小節の頭からの経過時間)  

### ::getConverter()  
楽譜のタイミング表記からミリ秒に変換するクラスを取得する  
**戻り値**  
`const score::ScoreTimeConverter&` インスタンスへの参照

### ::getLastError()
最後に発生したエラーを返す  
**戻り値**  
[`Error<ScoreManager::State>`](https://github.com/shirry0129/MusicGame/wiki/%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-%7C-Error)
のインスタンスの参照  
**備考**  
成功もエラーの一部として扱われます．  
そのため，クラス内でエラーが発生した後に成功が起きると，この関数は成功を返します．  

### ::getReader()
クラス内部で使用している`ScoreReader`クラスのインスタンスを返す  
**戻り値**  
インスタンスへの参照



