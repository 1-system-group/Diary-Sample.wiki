# .NET

### コーディング規約
- #### [EditorConfig](https://editorconfig.org)
  基本的なコードスタイルを設定するもの  
  Diary-SampleはLinuxでの動作を想定しているため
    - 文字コードは`UTF-8`
    - 改行コードは`LF`
    - それ以外は[EditorConfig の .NET コーディング規則の設定](https://docs.microsoft.com/ja-jp/visualstudio/ide/editorconfig-code-style-settings-reference?view=vs-2019)を元に設定

    プロジェクトフォルダの直下に`.editorconfig`ファイルを置くと、Visual Studioの設定でなくこちらの設定が優先的に使われる。

### フォーマッタ
- #### [dotnet-format](https://github.com/dotnet/format)  
  ある程度EditorConfigのルールに沿ってフォーマットしてくれる
  - [サポートするルール](https://github.com/dotnet/format/blob/master/docs/Supported-.editorconfig-options.md)
  - [Nugetパッケージ](https://www.nuget.org/packages/dotnet-format/)

### コードスタイルチェック
- #### [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers)  
  .NETにおけるJavaのCheckStyleの位置付けにあたるもの
  - [ルールセット](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/DOCUMENTATION.md)
  - [Nugetパッケージ](https://www.nuget.org/packages/StyleCop.Analyzers/)

### バグチェック
- #### [FxCopAnalyzers](https://github.com/dotnet/roslyn-analyzers#microsoftcodeanalysisfxcopanalyzers)  
  .NETにおけるJavaのSpotBugsの位置付けにあたるもの
  - [ルールセット](https://github.com/MicrosoftDocs/visualstudio-docs/blob/master/docs/code-quality/rule-set-reference.md)
  - [Nugetパッケージ](https://www.nuget.org/packages/Microsoft.CodeAnalysis.FxCopAnalyzers)
  - [インストール](https://docs.microsoft.com/ja-jp/visualstudio/code-quality/install-fxcop-analyzers?view=vs-2019)

---

# ASP.NET Core
[マニュアル](https://docs.microsoft.com/ja-jp/aspnet/core/?view=aspnetcore-3.1)  

[ASP.NET Core の基礎](https://docs.microsoft.com/ja-jp/aspnet/core/fundamentals/?view=aspnetcore-3.1)  
### MVCフレームワーク
- #### [ASP.NET Core MVC](https://docs.microsoft.com/ja-jp/aspnet/core/mvc/overview?view=aspnetcore-3.1)
  - [Razor](https://docs.microsoft.com/ja-jp/aspnet/core/razor-pages/?view=aspnetcore-3.1&tabs=visual-studio)

### Webクライアントライブラリ
  以下は.NETプロジェクトに最初から組み込まれている。
　ビューおよびクライアントバリデーションがjQueryをベースにしている。
  - [Bootstrap](https://getbootstrap.com)
  - [jquery-validation](https://jqueryvalidation.org)
  - [jQuery Unobtrusive Validation]()

---

# データベース

### ORM
- #### [Entity Framework Core](https://docs.microsoft.com/ja-jp/ef/core/)
  - [MySql.Data.EntityFrameworkCore](https://docs.microsoft.com/ja-jp/ef/core/providers/?tabs=dotnet-core-cli)
  - [Nugetパッケージ](https://www.nuget.org/packages/MySql.Data.EntityFrameworkCore)
  - [ドキュメント](https://dev.mysql.com/doc/connector-net/en/connector-net-entityframework-core.html)
  
  ORMはMicrosoftが提供しているEntity Framework Core以外もあるが、とりあえず標準のものを選択。  
  JPAのようにSQLを記述しないタイプのORMなので、生SQLを書いて実装したい場合は、他のORMが選択肢となりそう。

---

# テスト
[単体テスト](https://docs.microsoft.com/ja-jp/dotnet/core/testing/?pivots=xunit)

### テストフレームワーク
  - [xUnit](https://xunit.net/)
  - [moq](https://github.com/moq/moq4)

結合テスト

- E2Eテスト
  - [cypress](https://www.cypress.io/)  
    cypressはnodejs製のE2Eテストフレームワーク。  
    サポートするブラウザはChromeとEdge、FireFoxはベータ対応のため、クロスブラウザテストというよりは1つのブラウザでのUIテストを行う目的に向いている。  
    スクリプトはjsで記述する（jQueryの書き方に近い）  
    Seleniumのようにブラウザの遷移待ちとかでいちいちwaitを入れる必要がなく、勝手にその辺はやってくれる。  