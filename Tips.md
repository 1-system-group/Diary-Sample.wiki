# .NET

### コーディング規約
- #### [EditorConfig](https://editorconfig.org)
  基本的なコードスタイルを設定するもの  
  Diary-SampleはLinuxでの動作を想定しているため
    - 文字コードは`UTF-8`
    - 改行コードは`LF`
    - それ以外は[EditorConfig の .NET コーディング規則の設定](https://docs.microsoft.com/ja-jp/visualstudio/ide/editorconfig-code-style-settings-reference?view=vs-2019)を元に設定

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

### [データベースプロバイダー](https://docs.microsoft.com/ja-jp/ef/core/providers/?tabs=dotnet-core-cli)
- #### [MySql.Data.EntityFrameworkCore]()
  - [Nugetパッケージ](https://www.nuget.org/packages/MySql.Data.EntityFrameworkCore)
  - [ドキュメント](https://dev.mysql.com/doc/connector-net/en/connector-net-entityframework-core.html)

# データベース
- #### [MySql](https://dev.mysql.com/doc/refman/8.0/en/)