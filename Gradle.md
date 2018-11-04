## 5.0より廃止予定

### leftShift
* 対象：leftShift（<< も含む）が廃止される
* 対策：doLastを使用する

### 注釈処理
* 対象：注釈処理
* 対策：compileJava, compileTestJavaクロージャで、options.compilerArgs += ['-proc:none']を追加する
* 備考：
@Entity や @Dao と言ったアノテーションが注釈されたクラスやインタフェースを処理し、必要なクラスを自動生成する<br/>
また、注釈されたクラスやインタフェースの検証を行い、規約に従っていないソースコードを検出する<br/>
参考：[注釈処理](https://doma.readthedocs.io/ja/stable/annotation-processing/#id1)

### 独自Gradleラッパータスク
* 対象：Gradleラッパーの独自タスク
* 対策：wrapper.gradleVersionで指定