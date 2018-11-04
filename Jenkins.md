## システム設定
### Windowsにおけるコンソール、Javaコードの文字化け対応
* jenkins.xmlに以下設定を追加する<br/>
&lt;env name="JAVA_TOOL_OPTIONS" value="-Dfile.encoding=UTF-8"/&gt;

## プラグイン

### テスト
* JUnit Plugin：JUnitによるテストレポートファイルを収集
* Checkstyle Plugin：Checkstyleのレポートファイルを収集
* FindBugs Plugin：FindBugs/SpotBugsのレポートファイルを収集
* PMD Plugin：PMDのレポートファイルを収集
* Step Counter Plugin：ソースのステップ数を表示
* Task Scanner Plugin：TO-DOやSystem.out.printlnなど、不要なものがソースにないかチェック
* Warnings Plugin：ジョブ実行時の警告メッセージを収集
* JaCoCo Plugin：網羅率のレポートファイルを収集

### ジョブ
* Timestamper：コンソール出力にタイムスタンプ表示
* Job Configuration History Plugin：ジョブの変更履歴
* Build Trigger Badge Plugin：ジョブ実行が手動なのか自動なのかアイコンを視覚化
* Last Changes Plugin：バージョン管理ツールのリビジョン差分比較
* Configuration Slicing Plugin：複数のジョブを１画面で設定可能
* Clone Workspace SCM Plugin：ほかのジョブのワークスペースをコピー
* Dry Run Plug-in：Dry Run（リハーサルテスト）を実施

### システム
* Thin Backup：Jenkinsのバックアップ
* Role-based Authorization Strategy：ユーザ権限管理
* Email Extension Plugin：Eメールの拡張

### 参考
* [Jenkinsfile](https://qiita.com/Takumon/items/e266146c225d07b82c13)<br/>
* [Javaユーザに贈るJenkins 25のTips](https://www.slideshare.net/linoSth/javajenkins-25tips)