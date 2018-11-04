## Hooks
### post-commit
* wgetによりURLで実行するJenkinsジョブを指定する
* リクエストパラメータにより、ビルド対象のブランチ名をJenkinsジョブに送信する

**※ブランチ削除時にJenkinsジョブが実行されないようにすること**<br/>
* ブランチ削除の判別方法：svnlook changed → D     branches/{ブランチ名}/
