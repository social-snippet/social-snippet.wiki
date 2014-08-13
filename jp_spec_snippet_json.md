## Spec: snippet.json

### snippet.json について

`snippet.json` はリポジトリのメタ情報（リポジトリの名前や対象のプログラミング言語など）を記述する設定ファイルです。レジストラはこのファイルに記述されている情報を元にリポジトリを管理します。


### 記述例

`snippet.json` は JSON 形式のファイルです。以下がその記述例になります:

```json
    {
      "name": "my-snippet",
      "description": "ライブラリの説明など",
      "language": "C++",
      "url": [
        "https://github.com/my/repo",
        "http://url/to/website"
      ],
      "main": "path/to/source_dir",
      "license": "ライセンスの情報"
    }
```

### プロパティ

#### name プロパティ

_Required_

Type: `String`


リポジトリの名前を記述します。このプロパティは必須の情報です。レジストラはこのプロパティで指定した名前でリポジトリを区別するため、他のリポジトリと重複しないような名前を指定しなければなりません。

以下の文字をリポジトリの名前として利用することができます:

* アルファベット小文字（a-z）
* 数字（0-9）
* 記号: ドット、ハイフンとアンダースコア（'.' | '-' | '_'）

また、以下の制限があります:

* 64 文字以内
* 先頭の文字はアルファベット小文字（a-z）
* 記号の連続は禁止

##### OK

以下のようなリポジトリ名を指定することができます:

* my-snippet
* my_snippet.py
* my-2nd-snippet

##### NG

以下のようなリポジトリ名が制限されます:

* my---snippet
  * 記号を連続させることはできません
* MySnippet
  * アルファベットの大文字を使用することはできません
* 2nd.snippet
  * アルファベット小文字以外の文字で始めることはできません
* looooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooong-name
  * 64 文字を超える文字列を指定することはできません


#### language プロパティ

Type: `String` or `Array of String`

リポジトリが対象としているプログラミング言語を指定することができます。


#### description プロパティ

Type: `String`

リポジトリの説明を記述します。140文字までの任意の文字列を入力することができます。


#### main プロパティ

Type: `String` or `Array of String`

スニペットのソースコードが置かれているディレクトリを指定します。ここで指定したディレクトリに含まれるファイルのみをスニペットとして挿入することができます。


#### url プロパティ

Type: `String` or `Array of String`

ウェブサイトなどのURLを記述します。


#### license プロパティ

Type: `String` or `Array of String`

リポジトリのライセンスを記述します。

