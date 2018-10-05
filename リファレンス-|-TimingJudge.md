namespace musicgame
# class TimingJudge 
音楽ゲームで用いられる，入力のタイミング判定処理を行います

## ::TimingJudge
```
TimingJudge() noexcept;
```
#### 概要  
デフォルトコンストラクタ


## ::TimingJudge
```
TimingJudge(
        size_t numofKeys,
	const notes_t &_notes,
	const beg_judge_func_t &_judgeBegFunc = defaultBegJudgeFunc,
	const end_judge_func_t &_judgeEndFunc = defaultEndJudgeFunc,
	const missed_judge_func_t &_judgeMissedFunc = defaultMissedJudgeFunc,
	double enumRangeSec = 1.0  // amplitude
) noexcept;
```
#### 概要  
コンストラクタ  
判定に必要な準備をして構築  

※引数などの情報は`::create`を参照してください


## ::create
```
bool create(
        size_t numofKeys,
	const notes_t &_notes,
	const beg_judge_func_t &_judgeBegFunc = defaultBegJudgeFunc,
	const end_judge_func_t &_judgeEndFunc = defaultEndJudgeFunc,
	const missed_judge_func_t &_judgeMissedFunc = defaultMissedJudgeFunc,
	double _enumRangeSec = 1.0 // amplitude
) noexcept;
```

#### 概要  
ノーツ配置や判定関数を登録して，判定に必要な準備を行う  

#### 引数 
`numofKeys` 入力キーの数  
`_notes` 1譜面のノーツ配置情報   
`_judgeBegFunc` ノーツの始点を判定する関数のポインタ(オブジェクト)    
`_judgeEndFunc` ノーツの終点を判定する関数のポインタ(オブジェクト)  
`_judgeMissedFunc` 見逃したノーツを判定する関数のポインタ(オブジェクト)  
`_enumRangeSec` `_judgeBegFunc`に渡されるノーツの最大範囲  

#### 戻り値  
準備に成功すると`true`，失敗すると`false`を返します  

#### 備考  
*  `defaultBegJudgeFunc`, `defaultEndJudgeFunc`, `defaultMissedJudgeFunc`
はデフォルトで登録されている判定関数です．これらの関数は`class TimingJudge`内で定義されています．  
* `_enumRangeSec = 1.0`とすると，今の時間から1.0秒先に来るノーツまでが列挙され`_judgeBegFunc`に渡されます  
* `_enumRangeSec`に`0.0`以下を渡すと`false`を返します．


## ::clear
```
void clear();
```
#### 概要  
ノーツの配置情報，判定結果などのすべてのデータを解放する


## ::input
```
TimingJudge& input(
	size_t keyNum,
	bool isPressed
) noexcept;
```
#### 概要
入力キーの状態を登録する

#### 引数
`keyNum` キーの番号  
`isPressed` キーの状態 (押されていれば`true`, 離されていれば`false`)

#### 戻り値
`*this`

#### 備考
キーの番号が範囲外の場合，キーの状態は登録されません


## ::judge
```
using judge_results_t = std::vector<const JudgeResult*>; 

judge_results_t judge(
	double inputSec
) noexcept;
```
#### 概要  
入力判定を行う  
_**見逃しノーツの判定があるため，この関数は毎フレーム呼び出すようにしてください**_  

#### 引数  
`inputSec` 入力のタイミング (1小節の頭からの経過時間[秒])

#### 戻り値  
関数の呼び出しによって実行された，ノーツ判定の結果

>### struct JudgeResult
>ノーツの判定結果を格納します  
>
>`const Judgement result` 判定結果  
>`const double error` 入力の誤差[秒] (負数は入力が早かったことを表す) 
>
> ※他のメンバは[struct score::Note](https://github.com/shirry0129/MusicGame/wiki/%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-%7C-ScoreManager#struct-note)を参照してください
  
>### enum class Judgement
>判定結果の評価を表す定数です  
>
>`NONE` 判定されていない  
>`BEST` 1番良い評価  
>`BETTER` 2番目に良い評価  
>`GOOD` 3番目に良い評価  
>`NOTBAD` 4番目に良い評価  
>`BAD` 5番目に良い評価  
>`MISS` ミス  
>`HOLDBREAK` 長押しノーツを消す(判定済みにする)  
>`HOLDCONTINUE` 長押しノーツを残す

#### 備考 
* 毎フレームこの関数を実行してください．見逃しノーツが判定されないと，この関数の実行コストが徐々に大きくなります．
* `::input`で渡されたキーの状態をチェックして，判定処理を行います
* ノーツ情報が登録されていない状態で，この関数を呼び出すと空の判定結果を返します．  


## ::getResults
```
const std::vector<JudgeResult> &getResults() const noexcept;
```
#### 概要  
その時点までの判定結果を返す  

#### 戻り値  
判定結果を格納した`std::vector`への参照


## ::getJudgeStartNote
```
const score::Note *getJudgeStartNote(int keyNum) const noexcept;
```
#### 概要
判定対象のノーツの中で，一番早いタイミングのものを返す  

#### 引数
`keyNum` レーンの位置 (`struct Note::lane`の数字と対応)  

#### 戻り値 
その時点で，一番早く判定されるノートへのポインタ

#### 備考
`keyNum`が存在しないレーンを指していたり，レーンにノーツが存在しない場合は，`nullptr`を返します


## ::restart
```
void restart() noexcept;
```
#### 概要  
すべての判定結果をクリアし，最初から判定し直す  
