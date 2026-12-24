# Kitaguchi

Power Apps で実装した蔵書管理アプリ

ISBN を入力するか、バーコードを読み取ると、[openBD](https://openbd.jp/) または[国立国会図書館サーチ](https://ndlsearch.ndl.go.jp/)から書誌情報を取得します。

| 一覧 | 登録（書誌を取得したところ） |
| --- | --- |
| <img src="images/list.png" width="280" alt="蔵書の一覧。検索欄と並べ替えの項目があり、書名と著者が 2 列で並んでいる"> | <img src="images/edit.png" width="280" alt="登録画面。ISBN から取得した書名、著者、出版日、出版社、シリーズが入力されている"> |

## 構成

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| キャンバスアプリ | `BookManagementApp` | 蔵書の一覧、検索、登録、編集、削除 |
| クラウドフロー | `GetBookInformation` | openBD から書誌情報を取得する。見つからなければ国立国会図書館サーチから取得する |
| クラウドフロー | `CheckUserAgent` | モバイルのブラウザーかどうかを調べる |
| テーブル | `Book` (`ya_book`) | 蔵書 |

`src` に、ソリューションを展開したソースがあります。

## 導入

HTTP アクションと Dataverse を使えるライセンスが必要です。

1. [BookManagementSolution_1_1_0_0.zip](BookManagementSolution_1_1_0_0.zip) をインポートします。
2. フロー `GetBookInformation` と `CheckUserAgent` がオンになっていることを確認します。
3. アプリ `BookManagementApp` を開き、接続を許可します。

## 使い方

### 登録

1. 一覧の **+** を選択し、ISBN を入力します。**読取**で、バーコードも読み取れます。
2. **書誌を取得**を選択します。取得した内容は、保存する前に修正できます。
3. チェックマークを選択して保存します。

- 書名の末尾が「巻1」「(2)」「第3巻」などの場合は、巻数とシリーズ名を分けて入力します。
- 出版日が年または年月までしか分からない場合は、1 月または 1 日を補います。
- 書誌が見つからない場合と、サービスに接続できない場合は、メッセージを表示します。入力済みの内容は変わりません。

実行しているデバイスに応じたバーコードスキャナーを利用します (モバイル: [バーコード スキャナー コントロール](https://docs.microsoft.com/ja-jp/powerapps/maker/canvas-apps/controls/control-new-barcode-scanner)、PC: [Web バーコード スキャナー コントロール](https://docs.microsoft.com/ja-jp/powerapps/maker/canvas-apps/controls/control-barcodescanner))。

### 検索と並べ替え

- 書名、著者、出版社、ISBN の一部で検索できます。ISBN を 10 桁または 13 桁で入力すると、一致する蔵書だけを表示します。
- 書名、著者、出版社、出版日で並べ替えられます。

### 削除

削除した蔵書は、一覧に表示されなくなります。データは無効な行として残ります。直後であれば、一覧の下の**元に戻す**で戻せます。後から戻す場合は、テーブル `Book` のビュー「非アクティブなBooks」で行をアクティブにします。

## 1.0.0.0 からの更新

> [!WARNING]
> 1.0.0.0 の zip のアプリには、フローを直接呼び出せる署名付き URL が含まれていました。1.0.0.0 を作成した環境では、元のフロー `GetBookInformation`、`GetBookInformationFromNDL`、`CheckUserAgent` を無効にするか、削除してください。

- フロー `GetBookInformationFromNDL` とカスタムコネクタ `XMLtoJSON` は使わなくなりました。アンマネージドソリューションの更新では環境から消えないため、不要であれば削除してください。
- 国立国会図書館サーチから取得した出版日に、出版日ではなく書誌の登録日が入っていました。1.0.0.0 で登録した蔵書は、出版日を確認してください。

## ライセンス

[LICENSE](LICENSE) を参照してください。

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
