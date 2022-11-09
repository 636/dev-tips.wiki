# MyBatis Generator

## build.gradle 設定
```groovy
plugins {
    id "com.thinkimi.gradle.MybatisGenerator" version "2.4"
}

mybatisGenerator {
    verbose = true
    // 設定ファイルパス
    configFile = "${projectDir}/src/main/resources/generatorConfig.xml"
    
    // 設定ファイル内で利用する変数を定義する
    mybatisProperties = [
        'projectDir' : "${projectDir}",
        'jdbcUrl': 'jdbc:postgresql://example.com:5432/schema_name'
        ]
    
    dependencies {
        mybatisGenerator 'org.mybatis.generator:mybatis-generator-core:1.4.0'
        mybatisGenerator 'org.postgresql:postgresql:42.2.6'
        mybatisGenerator files("./hoge-custom-plugin.jar")
    }
}
```

## Generator Config Sample.
```xml
<!-- DB接続設定 -->
<jdbcConnection driverClass="org.postgresql.Driver" connectionURL="${jdbcUrl}" userId="postgres" password="postgres"></jdbcConnection>

<!-- 生成ファイルの日付はバージョン管理で再生成時に差分となるため、省略する -->
<commentGenerator>
    <property name="suppressDate" value="true" />
</commentGenerator>

<!-- Entityクラス -->
<javaModelGenerator targetPackage="com.example.dao" targetProject="${projectDir}/src/main/java">
    <property name="enableSubPackages" value="true" />
    <property name="trimStrings" value="true" />
</javaModelGenerator>
```