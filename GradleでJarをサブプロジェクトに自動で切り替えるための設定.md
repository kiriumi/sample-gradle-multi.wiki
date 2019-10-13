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

# 参考
- [公式](https://docs.gradle.org/current/dsl/org.gradle.api.artifacts.DependencySubstitutions.html)
- [GradleのResolutionStrategy](https://medium.com/@star_zero/gradle%E3%81%AEresolutionstrategy-dc948fb05b54)