# ACR Designer

[English](README.md) | 日本語 | [Français](README.fr.md)

ACR Designer は、ACR(AcrossReport)の帳票定義(JSON)を作成・編集するデスクトップアプリケーションです。

## 特長

- 帳票のデザイン(帯・コントロールの配置と設定、用紙サイズ)
- 新規作成時に、セクション型 / Free Canvas を選択
- テンプレートは JSON で保存・読み込み([ACR Generator](https://github.com/acrossreport/acr-generator) で作成した JSON も開けます)
- DB 接続:SQLite / SQL Server / PostgreSQL / MySQL / Oracle / Access(Access は Windows のみ)
- プレビュー、PDF・PNG・HTML 出力
- 日本語 / English / Français

## 動作環境

| OS | 状況 |
|---|---|
| Windows x64 | 対応 |
| Windows ARM64 | 対応 |
| macOS(Apple Silicon) | 対応 |
| macOS(Intel) | 対応 |
| Linux x64 | 対応 |
| Linux ARM64 | 対応 |

- 対応する Windows のバージョン:Windows 11
- macOS 14 以降(署名・公証済み)
- .NET ランタイムを同梱しているため、別途インストールは不要です

## ダウンロード

[Releases](https://github.com/acrossreport/acr-designer/releases) から、お使いの OS 用のファイルをダウンロードしてください。

- Windows x64:`AcrossReportDesigner-v0.1.5-win-x64.zip`(サンプルのテンプレート・データ付き)
- Windows ARM64:`AcrossReportDesigner-v0.1.5-win-arm64.zip`(サンプルのテンプレート・データ付き)
- macOS(Apple Silicon):`AcrossReportDesigner-v0.1.3-macos-arm64.zip`(サンプルのテンプレート・データ付き)
- macOS(Intel):`AcrossReportDesigner-v0.1.3-macos-x64.zip`(サンプルのテンプレート・データ付き)
- Linux x64:`AcrossReportDesigner-v0.1.5-linux-x64.zip`(サンプルのテンプレート・データ付き)
- Linux ARM64:`AcrossReportDesigner-v0.1.5-linux-arm64.zip`(サンプルのテンプレート・データ付き)

Windows と Linux は v0.1.5 です。macOS は署名・公証済みの [v0.1.3](https://github.com/acrossreport/acr-designer/releases/tag/v0.1.3) のままです。v0.1.3 は複数ページの定義に対応しておらず、v0.1.4 で直したバーコードの不具合(CODE128、NW-7、UPC-E、UPC-A、固定値のバーコード)があります。

## インストールと起動

1. ダウンロードした zip を任意のフォルダに展開します
2. Windows:展開したフォルダの中の `AcrossReportDesigner.exe` を実行します。Linux:`chmod +x AcrossReportDesigner` のあと `./AcrossReportDesigner` を実行します。macOS:`AcrossReportDesigner.app` をダブルクリックします。

初回起動時に、出力先の `Output` フォルダ(`PDF`・`PNG`・`html`)などが実行ファイルと同じ場所に自動で作られます。

macOS では、これらのフォルダとサンプルのテンプレート・データが、デスクトップの `AcrossReportDesigner` フォルダに作られます。既存のファイルは上書きしません。デスクトップへのアクセスを確認されたら、許可してください。

## 使い方

1. 新規作成でセクション型または Free Canvas を選ぶか、既存のテンプレート(JSON)を開きます
2. 帯・コントロールを配置し、プロパティを設定します
3. 必要に応じて DB に接続し、データを結合してプレビューします
4. PDF・PNG・HTML に出力します(exe の隣の `Output` フォルダ)
5. テンプレートを JSON で保存します

## フォントについて

帳票定義では、フォントを名前で指定します。指定と違うフォントが使われると(指定のフォントが入っていないために別のフォントで代用される場合など)、文字の幅が変わるため、文字が折り返したり、位置がずれたりします。これは正常な動作です。その場合は、定義を ACR Designer で開き、枠の幅か文字の大きさを調整してください。

## 出力について

PDF・PNG 出力は無償で、ウォーターマークは入りません。

## 関連リンク

- ACR Samples(サンプルテンプレート・データ。すぐに試せます):https://github.com/acrossreport/acr-data-samples
- ACR Generator:https://github.com/acrossreport/acr-generator
- ACR 仕様(JSON テンプレート):https://github.com/acrossreport/acr-spec
- 公式サイト:https://acrossreport.com

## ライセンス

本ソフトウェアのソースコードは公開していません。利用条件は [LICENSE](LICENSE) をご確認ください。

## お問い合わせ

across.support@gmail.com

---

© Across Systems Corporation
ACR の中間描画命令アーキテクチャは特許出願中です。
