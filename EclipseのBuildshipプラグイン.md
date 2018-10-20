変なマルチプロジェクト
サブプロジェクト名＋JAVAで同階層内をチェック

GradleのリフレッシュでEclipseの設定ファイルを作る方法

サブプロジェクトのbuild.gradleのdependenciesクロージャでdoEclipse()
masterに以下を設定

allprojects {

    apply plugin: 'java'
    apply plugin: 'eclipse'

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

    repositories {

         mavenCentral()
    }


   // Eclipseの.project設定
    eclipse.project {

        name = project.name
        buildCommand 'org.eclipse.buildship.core.gradleprojectbuilder'
        natures 'org.eclipse.buildship.core.gradleprojectnature'
    }

    // Eclipseプロジェクトの文字コード設定
    eclipseJdt {

        File prefs = file('.settings/org.eclipse.core.resources.prefs')
        prefs.write('''
            eclipse.preferences.version=1
            encoding/<project>=UTF-8
            '''.stripIndent())
    }

    // Eclipseプロジェクトの改行コード設定
    eclipseJdt {

        File prefs = file('.settings/org.eclipse.core.runtime.prefs')
        prefs.write('''
            eclipse.preferences.version=1
            line.separator=\\n
            '''.stripIndent())
    }
}
