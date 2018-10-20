変なマルチプロジェクト
サブプロジェクト名＋JAVAで同階層内をチェック

GradleのリフレッシュでEclipseの設定ファイルを作る方法

subprojectsクロージャ内で拡張プロパティにEclipseタスクの実行メソッドを作成
サブプロジェクトのbuild.gradleのdependenciesクロージャでdoEclipse()


    ext {

        doEclipse = {

            tasks.cleanEclipseClasspath.execute()
            tasks.cleanEclipseJdt.execute()
            tasks.cleanEclipseProject.execute()

            tasks.eclipseClasspath.execute()
            tasks.eclipseJdt.execute()
            tasks.eclipseProject.execute()
        }
    }