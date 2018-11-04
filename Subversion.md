## SVN-Hooks
### ブランチ削除の判別方法
* svnlookコマンドの実行結果が、最初の１文字がD（Delete）かつ、ブランチ名以降にリソースがない場合、ブランチ削除<br/>
例：svnlook changed → D     branches/{ブランチ名}/
