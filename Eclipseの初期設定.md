## Basic認証の有効化
* eclipse.iniに以下設定を追加：-Djdk.http.auth.tunneling.disabledSchemes=<br/>
※ Java 1.8_111より、Basic認証が無効化されたため、有効化する設定をしないとプロキシを通過しない