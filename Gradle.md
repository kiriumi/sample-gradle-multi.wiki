## Jarのバージョン管理
* バージョン名は、バージョン管理ツールのブランチ名を使用する

## ビルドスクリプトのクラスパス
* buildSrc/build.gradleのdependenciesに定義することで、全てのビルドスクリプト（外部スクリプトも含む）にクラスパスが通る


## プロキシ認証
* gradle.buildにプロキシ認証情報とBasic認証の有効化設定を行うこと<br/>
※Bssic認証の有効化：systemProp.jdk.http.auth.tunneling.disabledSchemes=""

## 5.0より廃止予定

### leftShift（<< も含む）
* 対策：doLastを使用する

### 注釈処理
* 対策：compileJava, compileTestJavaクロージャで、options.compilerArgs += ['-proc:none']を追加する<br/>
※注釈処理とは<br/>
@Entity や @Dao と言ったアノテーションが注釈されたクラスやインタフェースを処理し、必要なクラスを自動生成する<br/>
また、注釈されたクラスやインタフェースの検証を行い、規約に従っていないソースコードを検出する<br/>
参考：[注釈処理](https://doma.readthedocs.io/ja/stable/annotation-processing/#id1)

### 独自Gradleラッパータスク
* 対策：wrapper.gradleVersionで指定

### enableFeaturePreviewフラグ
* 対策：maven-publishが使用する上記フラグがデフォルトから削除されるため、setting.gradleで定義