build.gradle
```Gradle
configurations.all {
    resolutionStrategy.dependencySubstitution {
        // Jarをサブプロジェクトで置き換える
        substitute module('com.star_zero:mylibrary') with project(':mylibrary')
    }
}

dependencies {
    implementation 'com.star_zero:mylibrary:1.0.0'
}
```