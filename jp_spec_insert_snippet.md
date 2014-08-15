## Spec: Insert Snippet

### スニペットの挿入機能

#### 基本動作

スニペットを挿入するときは、ソースコード中のコメントとしてスニペットファイルを指定するタグを記述します。例えば、以下のような snip_func という関数を含むソースファイル snip_func.c があり:

```c
    // file: snip_func.c
    void snip_func() {
      // 処理
    }
```

同一のディレクトリに、以下のようなソースファイル main.c があるとき:

```c
    // file: main.c
    #include <stdio.h>

    // @snip <./snip_func.c>

    int main() {
      snip_func();
      return 0;
    }
```

main.cの4行目にあるコメントに含まれる `@snip <...>` の部分がスニペットファイルを指定するためのタグとなります。この場合、snip_func.c は main.c に対して以下のように挿入されます:

```c
    // file: main.c
    #include <stdio.h>

    // @snippet <./snip_func.c>
    // file: snip_func.c
    void snip_func() {
      // 処理
    }

    int main() {
      snip_func();
      return 0;
    }
```

スニペットを挿入した後も、`@snippet <...>` という形でタグが残ることに注意してください。このタグを残すことにより、既に挿入されているスニペットを再度挿入してしまうことを防ぐことができます。

#### スニペット間の依存関係

##### 単純な例

いま、2つのファイル（gcd.cpp, lcm.cpp）を含む math-repo というディレクトリが `math` リポジトリという名前でレジストラに登録されているものとします。lcm() 関数は計算に gcd() 関数を利用するため、lcm.cpp ファイル内で gcd.cpp ファイルをスニペットとして指定しています。

###### file: math-repo/gcd.cpp

```cpp
int gcd(int a, int b) {
  if (b == 0) return a;
  return gcd(b, a % b);
}
```

###### file: math-repo/lcm.cpp

```cpp
// @snip <gcd.cpp>
int lcm(int a, int b) {
  return a * b / gcd(a, b);
}
```

ここで、lcm.cpp ファイルに含まれる @snip タグを展開して、スニペットを挿入した状態でリポジトリに追加することも可能ですが、@snip タグを展開せずに残しておくことで、リポジトリの利用者がスニペットを挿入するときに、スニペット内部に含まれるタグを自動的に展開させることができます。


###### スニペットを挿入する

例えば、最小公倍数の計算をするために、math リポジトリの lcm() 関数を利用するケースを考えます。

```cpp
#include <cstdio>

// @snip <math:lcm.cpp>

int main() {
  int a = 1;
  int b = 2;
  printf("lcm(%d, %d) = %d\n", a, b, lcm(a, b));
  return 0;
}
```

スニペットの挿入を実行すると、以下のようなソースコードが出力されます。

```cpp
#include <cstdio>

// @snippet <math:gcd.cpp>
int gcd(int a, int b) {
  if (b == 0) return a;
  return gcd(b, a % b);
}

// @snippet <math:lcm.cpp>
int lcm(int a, int b) {
  return a * b / gcd(a, b);
}

int main() {
  int a = 1;
  int b = 2;
  printf("lcm(%d, %d) = %d\n", a, b, lcm(a, b));
  return 0;
}
```

lcm.cpp ファイルによって挿入された gcd.cpp ファイルについて、スニペット挿入後は lcm.cpp ファイルからの相対パスではなく、math リポジトリの gcd.cpp ファイルとして @snippet タグが残ります。


##### 複数ファイルから依存されているスニペットが存在するとき

mylib-repo ディレクトリが `mylib` リポジトリという名前でレジストラに登録されており、リポジトリ内部に以下のようなインターフェースクラスを実装している複数のクラスがあるものとします。

###### file: mylib-repo/my_interface.cpp

```cpp
class MyInterface;
```

###### file: mylib-repo/my_class_a.cpp

```cpp
// @snip <my_interface.cpp>
class MyClassA: MyInterface;
```

###### file: mylib-repo/my_class_b.cpp

```cpp
// @snip <my_interface.cpp>
class MyClassB: MyInterface;
```

###### file: mylib-repo/my_class_c.cpp

```cpp
// @snip <my_interface.cpp>
class MyClassC: MyInterface;
```

###### スニペットを挿入する

mylib リポジトリの各クラスを利用する場合を考えます。

```cpp
// @snip <mylib:my_class_a.cpp>
// @snip <mylib:my_class_b.cpp>
// @snip <mylib:my_class_c.cpp>

int main() {
  MyClassA my_a;
  MyClassB my_b;
  MyClassC my_c;

  // 処理...

  return 0;
}
```

このソースファイルに対してスニペットの挿入を実行すると、以下のようなソースコードが出力されます。

```cpp
// @snippet <mylib:my_interface.cpp>
class MyInterface;
// @snippet <mylib:my_class_a.cpp>
class MyClassA: MyInterface;
// @snippet <mylib:my_class_b.cpp>
class MyClassB: MyInterface;
// @snippet <mylib:my_class_c.cpp>
class MyClassC: MyInterface;

int main() {
  MyClassA my_a;
  MyClassB my_b;
  MyClassC my_c;

  // 処理...

  return 0;
}
```

既に挿入されているスニペットは再度挿入されないことに注意してください。

```cpp
// @snip <mylib:my_class_a.cpp>
// @snip <mylib:my_class_b.cpp>
// @snip <mylib:my_class_c.cpp>
// @snip <mylib:my_interface.cpp>
```

例えば、先ほどのソースコードを少し編集し、上記の順でタグを記述したテキストに対してスニペットの挿入を実行した場合でも、スニペット挿入後に出力されるソースコードは変わりありません。

