lombok官网：https://projectlombok.org/ <br>
jar包下载路径：https://projectlombok.org/download <br>
lombok features：https://projectlombok.org/features/all<br>

***
安装 
1. 下载 lombok.jar,将lombok.jar移到eclipse的安装目录 <br>
![](https://img-blog.csdn.net/20170819175057503?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvaWNlY29vbGFf/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
2. 在eclipse.in文件最后加入下面两行<br>
`-Xbootclasspath/a:lombok.jar `<br>
`-javaagent:lombok.jar`
3. 重启eclipse，进行代码测试<br>