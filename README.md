## 回答と解説

Exception in thread "main" java.lang.ClassCastException: class SuperClass cannot be cast to class SubClass (SuperClass and SubClass are in unnamed module of loader 'app') at SubClass.main(SubClass.java:5)

アップキャスト自動変換
自動実行: SuperClass s = new SubClass(); のように、特別な記述なしに自動で変換されます。

ダウンキャスト

実行時にClassCastExceptionが発生する可能性があるため注意が必要です。

### 解説
実際に動作するのは親クラスでサブクラスとしての差分を持っていないため例外が発生します

```java
class Animal {}
class Dog extends Animal {
    void bark() {
        System.out.println("ワンワン！");
    }
}

// 親クラス型で子クラスのインスタンスを保持（アップキャスト）
Animal a = new Dog();

// ダウンキャストして子クラスのメソッドを呼び出す
if (a instanceof Dog) { // instanceofで型チェック
    Dog d = (Dog) a; // ダウンキャスト (変数の型) ダウンキャストしたい変数
    d.bark(); // 子クラスのメソッドを呼び出せる
}
```