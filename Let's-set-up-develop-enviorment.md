
# spring boot とは？<br>
## 概要的な情報
http://www.techscore.com/blog/2014/05/01/spring-boot-introduction/
note:
### Spring Freamwork Document<br>
http://docs.spring.io/spring/docs/current/spring-framework-reference/html/index.html


http://jsug-spring-boot-handson.readthedocs.org/en/latest/index.html#<br>
こちらのハンズオンの実行ログ

latest java (今回は Java SE Development Kit 8u65)<br>
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html


自分の環境では、"/System/Library/Java/JavaVirtualMachines/" 以下になっていたが、
jdk のインストール先は、"/Library/Java/JavaVirtualMachines/" だった為、JAVA_HOMEのパスを変更。

```
$ vim ~/.bash_profile 
export JAVA_HOME=$(/usr/libexec/java_home)
を追記
$ source ~/.bash_profile
```
※ "/usr/libexec/java_home" はinstall されているjava情報を教えてくれる便利なcommand　

Maven 3のインストール<br>
http://weblabo.oscasierra.net/install-maven-31-macosx-with-homebrew/


IntelliJ<br>
https://www.jetbrains.com/idea/download/

Lombok install<br>
http://siosio.hatenablog.com/entry/2013/12/23/000054

Lombokとは？<br>
http://codezine.jp/article/detail/7274