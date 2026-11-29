(systemd-report)=
# systemdにローカルのIncusヘルスを報告

v260以降のsystemdが稼働するシステムでは、Incusは少数のローカルヘルスメトリクスをsystemdに公開します。

ホストのsystemdが`systemd-report`を提供する場合にレポートが自動で有効になります。

現在のレポートは以下のコマンドで見れます：

```bash
systemd-report metrics org.linuxcontainers.Incus
```

メトリックの説明は以下のコマンドで見れます：

```bash
systemd-report describe org.linuxcontainers.Incus
```

systemdのレポートは`/1.0/metrics`エンドポイントとそのネットワーク設定とは独立です。Prometheusメトリクスエンドポイントとは違って、インスタンス毎のリソース使用量というよりもIncusのオペレーション上のヘルス状態の小さなスナップショットを報告します。

以下のメトリクスが報告されます：

* `databaseReadAvailable`
  Incusが読み取り専用のデータベース問い合わせの実行を成功しているときは`1`でそうでない場合は`0`です。これはデータベースへの書き込みは検証しません。

* `instanceTypeAvailable`
  各インスタンスタイプのキャッシュされたIncusサポートプローブの結果を報告します。インスタンスを起動しようとするわけではありません。

* `unresolvedWarnings`
  ローカルノードに関連付けられている新しく認識されている警告の数を報告します。解消した警告とクラスターにまたがる警告は除外されます。

  データベースが読み取れない場合、このメトリックは`0`として報告されるのではなく省略されます。

systemd自身はIncusサービスが実行中かどうかを報告します。ですのでIncusは自身のデーモンが停止しているか無反応かどうかを報告はしません。

報告された警告を確認するには、以下のコマンドを使います：

```bash
incus warning list --all
```

さらに追加の状況を調べるためにIncusデーモンログをチェックします。

レポートのソケットは以下の場所にあります：

```text
/run/systemd/report/org.linuxcontainers.Incus
```

ソケットはローカルユーザーからアクセス可能です。
