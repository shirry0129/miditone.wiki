namespace score
# class Error
```
namespace score {
	template <class T>
	class Error;

        using char_type = char;
	using create_errmsg_func_t = std::function<std::basic_string<char_type>(T)>;
}	
```
エラーコードやその内容を表現します


## ::Error
```
// (1)
Error(T value, const get_errormsg_func_t& _msgFunc = defaultMsgFunc) noexcept
        : msgFunc(_msgFunc), errorVal(value);
// (2)
Error(const get_errormsg_func_t& _msgFunc = defaultMsgFunc) noexcept
		: msgFunc(_msgFunc), errorVal(static_cast<T>(0));
```
#### 概要
コンストラクタ  
(1) エラーと，メッセージ作成用の関数を登録して構築  
(2) メッセージ作成用の関数を登録して構築

#### 備考
`defaultMsgFunc`はデフォルトで定義されているメッセージ作成関数です．  
この関数はエラー内容にかかわらず，必ず空の文字列を返します．


## ::assign
```
const Error<T> &assign(T value) noexcept;
```
#### 概要
エラーを再代入する

#### 引数
`value` エラー定数

#### 戻り値
`*this`


## ::operator=
```
Error& operator= (T _errVal) noexcept;
```
#### 概要
エラーを再代入する

#### 引数
`_errVal` エラー定数

#### 戻り値
`*this`

#### 備考
内部で`::assign`が呼ばれます


## ::get
```
T get() const noexcept;
```
#### 概要
格納されているエラーを取得する

#### 戻り値
エラー定数


## ::getCode
```
int getCode() const noexcept;
```
#### 概要
エラーコードを取得する

#### 戻り値
エラーコード


## ::getMessage
```
std::string getMessage() const noexcept;
```
#### 概要
エラー内容を取得する

#### 戻り値
エラーの内容を表す文字列

#### 備考
コンストラクタで設定した関数が，`getMessage()`内で呼ばれます．  
メッセージ作成用の関数を設定していない場合は，常に空の文字列が返ります．


## ::isError
```
bool isError() const noexcept;
```
#### 概要
エラーかどうか返す

#### 戻り値
エラーなら`true`，そうでないなら`false`


## ::_getErrorMsgFunc
```
const get_errormsg_func_t &_getErrorMsgFunc() const noexcept;
```
#### 概要
メッセージ作成用の関数を取得する

#### 戻り値
メッセージ作成用の関数へのポインタの参照  
  
<br>

***  

## 非メンバ関数  
## ::operator==
```
template<class T>
bool operator==(const Error<T> &L, const Error<T> &R);

template<class T>
bool operator==(const Error<T> &L, const T &R);

template<class T>
bool operator==(const T &L, const Error<T> &R)
```
#### 概要
エラーコードが等しいか返す

#### 引数
`L` 左辺  
`R` 右辺

#### 戻り値
両辺のエラーコードが等しいなら`true`，異なるなら`false`


## ::operator!=
```
template<class T>
bool operator!=(const Error<T> &L, const Error<T> &R);

template<class T>
bool operator!=(const Error<T> &L, const T &R);

template<class T>
bool operator!=(const T &L, const Error<T> &R)
```
#### 概要
エラーコードが異なるか返す

#### 引数
`L` 左辺  
`R` 右辺

#### 戻り値
両辺のエラーコードが異なるなら`true`，等しいなら`false`