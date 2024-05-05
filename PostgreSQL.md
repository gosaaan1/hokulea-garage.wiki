## [アプリケーションのデータベーススキーマの推奨事項](https://wiki.postgresql.org/wiki/Database_Schema_Recommendations_for_an_Application#:~:text=The%20recommendation%20is%20to%20create%20a%20single%20database,it%20is%20recommended%20to%20remove%20the%20public%20schema.)

- 複数の名前付きスキーマを持つ 1 つのデータベースを作成することをお勧めします。これは、複数のデータベースを作成し、オブジェクトを「パブリック」スキーマ内に格納する一般的な(および古い)方法とは異なります。さらに、パブリックスキーマを削除することをお勧めします。
    - スキーマ間オブジェクトへのアクセスは、単一のデータベース接続から可能です。
    - スキーマへのアクセス権の付与は、pg_hba.conf ファイルの再構成ではなく、GRANT ステートメントによって実行されます。
    - スキーマは、オブジェクトの分離と名前の間隔に関する ANSI 標準です。
    - 1 つのサーバー (PostgreSQL クラスター) 内で 1 つのデータベースのみを管理します。

## [Cloud SQL for PostgreSQL のドキュメント](https://cloud.google.com/sql/docs/postgres?hl=ja)

