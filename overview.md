# azuki の概要

これは、[sylms Explorer](sylms_explorer.md) のバックエンドとなるアプリケーションです。

このアプリケーションに検索クエリなどを HTTP の GET や POST リクエストで送ることによって、レスポンスとして検索結果などを取得できます。

以下のような機能があります。

- 科目検索
    - 以下の要素を組み合わせられます
        - 科目番号
        - 科目名
        - 授業概要
        - 曜日・時限
        - 開講時期
    - 検索結果を CSV / JSON 形式で取得
- ファセット検索用の科目数取得

## 構築

azuki は様々な方法で構築できます。ここでは Docker Compose を使った構築方法を取り上げます。

1. 必要な環境変数を設定します。

    以下のようにして構築に必要な環境変数を `.env` に設定します。例は `.env.example` にあります。

    ```
    $ cp .env.example .env
    $ vim .env
    ```

2. 科目情報を DB に投入します。

    [KdB](https://kdb.tsukuba.ac.jp/) から全科目情報を CSV 形式でエクスポートします。
    エクスポートした CSV ファイルを `docker-compose.yaml` と同じディレクトリに `kdb.csv` としてコピーします（もしくは必要に応じて `docker-compose.yaml` の `services.csv2sql.volumes` を編集します）。

    [csv2sql](https://github.com/sylms/csv2sql)（CSV 形式の科目情報を DB に流し込む自作ツール）を起動して科目情報を DB に投入します。

    ```
    $ docker-compose up -d csv2sql
    ```

3. メインの検索アプリケーションとなる azuki を起動します。

    ```
    $ docker-compose up -d azuki
    ```

    `docker-compose.yaml` をそのまま利用した場合 azuki は `127.0.0.1:${PORT}` で待ち受けます。
