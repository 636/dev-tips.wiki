## GradleによるEclipseへのFormatter, CheckStyle設定

### build.gradle 設定
```groovy
plugins {
    id 'java'
    id 'eclipse'
}

// Eclipseによる開発時の初期設定
eclipse {
    project {
        natures = [
            'org.eclipse.buildship.core.gradleprojectnature',
            'net.sf.eclipsecs.core.CheckstyleNature'
        ]

        buildCommand 'org.eclipse.buildship.core.gradleprojectbuilder'
        buildCommand 'net.sf.eclipsecs.core.CheckstyleBuilder'
    }

    jdt.file {
        withProperties { properties -> 
            // CheckStyleファイルの指定
            def formatter = new XmlSlurper().parse("${projectDir}/config/formatter/formatter.xml");
            formatter.profile.each {
                if (it.@name.equals('eclipse-formatter')) {
                    it.setting.each {
                        properties.put(it.@id as String, it.@value as String)
                    }
                }
            }
        }
    }
}

// Checkstyle 設定ファイルの生成
tasks['eclipse'].doLast {
    String xmlFilePath = "config/checkstyle/checkstyle.xml";
    File checkstyle = new File("${projectDir}/.checkstyle")
    checkstyle.text = """<?xml version="1.0" encoding="UTF-8"?>
                        |<fileset-config file-format-version="1.2.0" simple-config="false" sync-formatter="false">
                        |  <local-check-config name="custom" location=${xmlFilePath} type="project" description="">
                        |    <additional-data name="protect-config-file" value="false"/>
                        |  </local-check-config>
                        |  <fileset name="All" enabled="true" check-config-name="custom" local="true">
                        |    <file-match-pattern match-pattern="\\.java\$" include-pattern="true"/>
                        |  </fileset>
                        |</fileset-config>""".stripMargin()
}
// Checkstyle 設定ファイルの削除
tasks['cleanEclipse'].doLast {
    File checkstyle = new File("${projectDir}/.checkstyle")
    if (checkstyle.exists()) {
        checkstyle.delete()
    }
}
```