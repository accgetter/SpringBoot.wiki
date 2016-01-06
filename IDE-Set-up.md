## 1. IDE セットアップ
IDEは2種類あります。「IntelliJ IDEA」 か 「STS」を任意で選択してください。

### 1-1. IntelliJ IDEA
#### 1-1-1. インストーラーをDL
[https://www.jetbrains.com/idea/#chooseYourEdition](https://www.jetbrains.com/idea/#chooseYourEdition)<br>

#### 1-1-2. 既存プロジェクトのインポート
[Welcome to IntelliJ IDEA] - Import Project<br>
[Select File or Directory to Import] - git clone したディレクトリを選択<br>
[Import Project] - Mavenを選択　-> Next<br>
[Import Project] - Import Maven projects automatically にチェック -> Next<br>
[Import Project] - そのまま -> Next<br>
[Import Project] - JDKのインストールディレクトリを選択する -> Next<br>
[Import Project] - そのまま -> Finish<br>
右下に!マークが表示されているのでクリック<br>
Add root リンクをクリック<br>

#### 1-1-3. Database Navigator インストール
1. intellij IDEA を起動
2. shift-key 二回
3. plugin manager を起動
4. "Database Navigator"　で検索しインストール



### 1-2. Spring Toos Suite （STS）
#### 1-2-1. インストーラーをDL
[http://dist.springsource.com/release/STS/3.7.2.RELEASE/dist/e4.5/spring-tool-suite-3.7.2.RELEASE-e4.5.1-macosx-cocoa-x86_64.tar.gz](http://dist.springsource.com/release/STS/3.7.2.RELEASE/dist/e4.5/spring-tool-suite-3.7.2.RELEASE-e4.5.1-macosx-cocoa-x86_64.tar.gz)<br>

#### 1-2-2. 既存プロジェクトのインポート
[Workspace Launcher] - git clone したディレクトリ以外を選択<br>
[Menu File] - Import<br>
[Import] - Maven > Existing Maven Project を選択 -> Next<br>
[Import Maven Project] - git clone したディレクトリを選択＆チェック -> Finish<br>