# UltraChart – グラフのY軸を0から始めたい、Y軸の範囲を指定したい

UltraChart の Y 軸の範囲を、0 から始めたり、特定の範囲に指定したりするサンプルです。
何も指定しないと、Y 軸の範囲はデータの最小値と最大値から自動で決まります。`RangeType` を `AxisRangeType.Custom` にして、`RangeMin` と `RangeMax` を指定すると、範囲を固定できます。
このサンプルでは、Y 軸を 0 以上 20 以下にしています。

詳しい解説は、KB 記事「[UltraChart – グラフのY軸を0から始めたい、Y軸の範囲を指定したい](https://kb.jp.infragistics.com/?p=9474)」を参照してください。

## ポイント

- [KB9474_UltraChart_YAxisRange_WindowsFormsApp1/.../Form1.cs](KB9474_UltraChart_YAxisRange_WindowsFormsApp1/KB9474_UltraChart_YAxisRange_WindowsFormsApp1/Form1.cs): Windows Forms 版。`ultraChart1.Axis.Y` の `RangeType`、`RangeMin`、`RangeMax` を設定しています。
- [KB9474_UltraChart_YAxisRange_WebApplication1/.../WebForm1.aspx.cs](KB9474_UltraChart_YAxisRange_WebApplication1/KB9474_UltraChart_YAxisRange_WebApplication1/WebForm1.aspx.cs): Web Forms 版。同じ設定を `UltraChart1.Axis.Y` に行っています。

## 実行方法

Windows Forms 版は、Visual Studio でソリューション (`KB9474_UltraChart_YAxisRange_WindowsFormsApp1/KB9474_UltraChart_YAxisRange_WindowsFormsApp1.sln`) を開いて実行してください。Web Forms 版は、ASP.NET Web アプリケーションのソリューション (`KB9474_UltraChart_YAxisRange_WebApplication1/KB9474_UltraChart_YAxisRange_WebApplication1.sln`) を、Visual Studio で開いて実行してください。
ターゲットフレームワークはすべて .NET Framework 4.8 で、Infragistics の 22.1 のアセンブリ (`Infragistics4.Win.UltraWinChart.v22.1`、`Infragistics45.WebUI.UltraWebChart.v22.1` など) を参照します。実行には、Infragistics Ultimate UI for Windows Forms と Ultimate UI for ASP.NET のインストールが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
