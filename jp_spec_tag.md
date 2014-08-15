## Spec: Tag

### タグの構文

**Syntax**: {Prefix} ( "_@snip_" | "_@snippet_" ) {任意の空白} "_<_" {_スニペットパス_} "_>_" {Suffix}

Prefix, Suffix は任意の文字列です。Prefix, Suffix と空白部分はスニペット挿入後も保存されます。

ソースコード中に含まれる以下のような文字列がタグとして認識されます。

* Before: `// @snip <path/to/file.cpp>`
  * After: `// @snippet <path/to/file.cpp>`
* Before: `# @snip<path/to/file.py>`
  * After: `# @snippet<path/to/file.py>`
* Before: `/* @snip <path/to/file.c> */`
  * After: `/* @snippet <path/to/file.c> */`

### スニペットパスについて

#### ファイルシステムのファイルパスを指定する

##### 相対パスによる指定

相対パスによる指定方法は2通りあります。それぞれの記述例は以下のようになります:

* `path/to/file`
* `./path/to/file`

##### 絶対パスによる指定

絶対パスによる指定は以下のようになります:

* `/path/to/file`


#### リポジトリのファイルパスを指定する

リポジトリのソースディレクトリから `path/to/file` というパスにあるファイルを指定する場合の書き方の例です:

* `repo:path/to/file`
* `repo:/path/to/file`


### リポジトリのバージョン指定について

#### バージョン文字列

リポジトリのスニペットパスを指定するときに、リポジトリのバージョンを指定することができます。

* `@snip <{repo}#{repo-version}:path/to/file>`
* `@snippet <{repo}#{repo-version}:path/to/file>`

##### 目的

* ライブラリを開発するときに挿入するスニペットのバージョンを固定できるようにする
* スニペット挿入時に自動的にバージョン情報を付与し、挿入されたスニペットのバージョンを確認できるようにする

##### 記述例

* `// @snip <my-repo#0.0.1:path/to/file.cpp>`
* `# @snip <my-repo#1.2.3:path/to/file.rb>`

##### VCS（Git など）の参照やハッシュ値を指定

バージョン文字列には VCS の参照やハッシュ値を指定することができます

* `// @snip <my-repo#master:path/to/file.cpp>`
* `// @snip <my-repo#next:path/to/file.cpp>`
* `// @snip <my-repo#d5ca5f:path/to/file.cpp>`
* `# @snip <my-repo#f85fb7:path/to/file.rb>`

