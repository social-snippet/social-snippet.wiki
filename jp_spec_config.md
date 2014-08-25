## Spec: Configuration

### 環境変数

#### `$SOCIAL_SNIPPET_HOME`

デフォルト: `$HOME/.social-snippet`

`SOCIAL_SNIPPET_HOME` 環境変数を設定すると、ホームディレクトリを変更することができます。デフォルトでは `$HOME/.social-snippet` が設定されます。

### ホームディレクトリ

ホームディレクトリには、システムで利用するファイルやディレクトリが格納されます。

#### repo/

VCS リポジトリが格納されます。

```text
    $SOCIAL_SNIPPET_HOME/
      |
      -- repo/
          |
          |- snippet_repo/
          |   |- .git/
          |   |- social_snippet.json
          |   |- Snipfile
          |   ...
          ...
```

#### repo_cache/

スニペットリポジトリごとに、各バージョンのファイルがキャッシュされます。スニペットとして挿入されたバージョンが、このディレクトリ内に展開されます。バージョン文字列ではない VCS の参照をキャッシュする場合は、対応するコミット ID の先頭から8文字をキャッシュ先のディレクトリ名として利用します。

```text
   $SOCIAL_SNIPPET_HOME/
     |
     -- repo_cache/
         |
         |- snippet_repo/
         |   |
         |   |- 0.0.1/
         |   |   |- social_snippet.json
         |   |   |- Snipfile
         |   |   ...
         |   |
         |   |- 0.0.2/
         |   |   |- social_snippet.json
         |   |   |- Snipfile
         |   |   ...
         |   |
         |   |- e34e7364/
         |   |   |- social_snippet.json
         |   |   |- Snipfile
         |   |   ...
         |   ...
         ...
```

