# 配置依赖

在使用mybatis的maven工程中添加如下依赖

    <dependency>	
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis</artifactId>
    </dependency>

    <dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis-spring</artifactId>
    </dependency>

 当前仅以maven依赖为例，普通的java工程需要单独获取jar包并依赖。

如果使用maven插件的generator,依赖配置如下

    <build>
        <plugins>
            <plugin>
                <!-- 用于mybatis编译-->
                <groupId>org.mybatis.generator</groupId>
                <artifactId>mybatis-generator-maven-plugin</artifactId>
                <version>1.3.2</version>
                <dependencies>
                    <dependency>
                        <groupId>test</groupId>
                        <artifactId>test</artifactId>
                        <version>0.0.1</version>
                    </dependency>
                </dependencies>
                <configuration>
                    <verbose>true</verbose>
                    <overwrite>true</overwrite>
                </configuration>

            </plugin>
        </plugins>
    </build>

maven命令行为

    mybatis-generator:generate -e