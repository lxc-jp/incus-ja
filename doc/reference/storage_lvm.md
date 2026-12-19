(storage-lvm)=
# LVM - `lvm`

{abbr}`LVM (Logical Volume Manager)` はファイルシステムというよりストレージマネージメントフレームワークです。
これは物理ストレージデバイスを管理するのに使用され、複数のストレージボリュームを作成し、配下の物理ストレージデバイスを使用し仮想化できるようにします。

この過程で物理ストレージをオーバーコミットすることが可能で、すべての利用可能なストレージが同時に使用されるわけではないシナリオに対して柔軟性を提供できることに注意してください。

LVM を使用するにはマシン上に `lvm2` がインストールされていることを確認してください。


LVM は複数の物理ストレージデバイスを組み合わせて *ボリュームグループ* にすることができます。
その後このボリュームグループから異なるタイプの *論理ボリューム* を割り当てることができます。

サポートされるボリュームタイプの 1 つに *thin pool* があります。これは許可された最大サイズの合計は利用可能な物理ストレージより大きいような薄くプロビジョンされたボリュームを作成することでリソースをオーバーコミットすることを可能にします。
別のタイプは *ボリュームスナップショット* でこれは論理ボリュームの特定の状態をキャプチャーします。

## Incus の `lvm` ドライバー

Incus の `lvm` ドライバーはイメージに論理ボリュームを、インスタンスとスナップショットにボリュームスナップショットを使用します。

Incus はボリュームグループを完全制御できると想定しています。
このため、 Incus が所有しないファイルシステムエンティティは Incus が消してしまうかもしれないので、LVM ボリュームグループ内に置くべきではありません。
しかし、既存のボリュームグループを再利用する必要がある場合（たとえば、あなたの環境ではボリュームグループが 1 つしかない場合）、[`lvm.vg.force_reuse`](storage-lvm-pool-config) を設定することでこれは可能です。

デフォルトでは LVM ストレージプールは LVM thin pool を使用しその中にすべての Incus ストレージエンティティ（イメージ、インスタンス、カスタムボリューム）の論理ボリュームを作成します。
この挙動はプール作成時に [`lvm.use_thinpool`](storage-lvm-pool-config) を `false` に設定することで変更できます。
この場合、Incus はスナップショットでないすべてのストレージエンティティに "通常の" 論理ボリュームを使用します。
これは深刻なパフォーマンスの低下とディスクの空き容量の低下を `lvm` ドライバーに必然的にもたらすことに注意してください（スピードとストレージ使用量の両面で `dir` ドライバーに近くなります）。
この理由は thin pool でない論理ボリュームがスナップショットのスナップショットをサポートしないため、ほとんどのストレージ操作が `rsync` の使用にフォールバックするためです。
さらに、 thin でないスナップショットは作成時に最大のサイズのストレージを予約しなければならないため、 thin スナップショットよりもはるかに大容量のストレージを使用するからです。
このため、このオプションはどうしても必要なユースケースの場合にのみ選択すべきです。

インスタンスの入れ替わりが激しい環境（たとえば、継続的インテグレーション）では、Incus の操作が遅くなるのを回避するため `/etc/lvm/lvm.conf` 内のバックアップの `retain_min` と `retain_days` 設定を調整すべきです。

(storage-lvmcluster)=
## Incus の `lvmcluster` ドライバー

クラスタ内で使用できる第 2 の `lvmcluster` が利用可能です。

これは `lvmlockd` と `sanlock` デーモンに依存し、共有されたディスクや一組のディスクについての分散ロックを提供します。

これは LVM ストレージプールのバッキングとして `FiberChannel LUN`、 `NVMEoF/NVMEoTCP` ディスク、`iSCSI` ドライブのようなリモートの共有されたブロックデバイスを使用可能にします。

```{note}
Thin provisioning はクラスタ LVM とは互換性がないので、ディスク使用量が増えます。
```

これを Incus で使うには、以下が必要です:

- 全てのクラスタメンバーに共有されたブロックデバイスを用意する
- `lvm`、`lvmlockd`、`sanlock` に必要なパッケージをインストールする
- `/etc/lvm/lvm.conf` 内で `use_lvmlockd = 1` と設定し `lvmlockd` を有効にする
- `/etc/lvm/lvmlocal.conf` 内に (クラスタ内で) ユニークな `host_id` の値を設定する
- `lvmlockd` と `sanlock` デーモンの両方を稼働する

稼働中のインスタンスのボリューム（インスタンスのrootディスク、VMの設定ボリューム、従属するカスタムボリューム）はインスタンスを実行しているクラスターメンバーにより排他的にロックされます。インスタンスが停止または移動されるまで他のメンバーはそれらのインスタンスをアクティベートできません。このため、クラスターヒーリングでは到達できないメンバー上で稼働を続けているインスタンスを起動することもできません。スナップショット、イメージ、ISOボリュームと他のカスタムボリュームは共有モードでアクティベートされます。共有ストレージへのアクセスを失ったメンバーに対する保護は`sanlock`ウォッチドッグ（`wdmd`）に依存します。

### ロックデーモンの更新

ストレージプールを使用中のクラスターメンバーでは、`lvmlockd`、`sanlock`、`wdmd`は停止あるいは再起動してはいけません。
これらのデーモンは共有されたボリュームグループが使用中の間はリクエストを無視し、それらの`systemd`のユニットは失敗の状態のままとなり、LVMに`lvmlockd`がいなくなったと信じ込ませることができます。
その時点から、そのメンバーは再起動するまで、メンバー上でボリュームは作成、アクティベート、デアクティベートができません。

パッケージのアップデートの際にはサービスが自身で再起動を決して行わないように注意し、退避したクラスターメンバーの計画的な再起動の一部としてのみ更新を行うようにしてください（{ref}`cluster-evacuate`を参照）。

DebianとUbuntuでは、これは2つの変更を行います：

- `lvm2-lockd`パッケージは`lvmlockd.service`と`lvmlocks.service`を更新されるたびに再起動します。
  `lvm2`、`lvm2-lockd`、`sanlock`パッケージをホールドする（`apt-mark hold`）か、`lvmlockd.service`、`lvmlocks.service`、`sanlock.service`、`wdmd.service`の`stop`と`restart`アクションについて`101`で終了するようなスクリプトを`/usr/sbin/policy-rc.d`にデプロイします。
- `needrestart`はライブラリの更新後にサービスを再起動し、Ubuntu 24.04以降ではunattendedアップデートの場合でも自動でそうします。
  `/etc/needrestart/conf.d/lvmcluster.conf`などのファイルでサービスを除外してください：

  ```
  $nrconf{override_rc}{qr(^lvmlockd\.service$)} = 0;
  $nrconf{override_rc}{qr(^lvmlocks\.service$)} = 0;
  $nrconf{override_rc}{qr(^sanlock\.service$)} = 0;
  $nrconf{override_rc}{qr(^wdmd\.service$)} = 0;
  ```

```{warning}
`lvmcluster`には以下の制限があります：

   - 共有されたカスタムストレージボリュームのスナップショットはサポートされません。
   - rawブロックボリュームのスナップショットはサポートされません。
   - `raw`カスタムボリュームのみが`security.shared`オプションをサポートします。
```

## 設定オプション

`lvm` ドライバーを使うストレージプールとこれらのプール内のストレージボリュームには以下の設定オプションが利用できます。

(storage-lvm-pool-config)=
## ストレージプール設定

% Include content from [config_options.txt](../config_options.txt)
```{include} ../config_options.txt
    :start-after: <!-- config group storage_lvm-common start -->
    :end-before: <!-- config group storage_lvm-common end -->
```

{{volume_configuration}}

(storage-lvm-vol-config)=
## ストレージボリューム設定

% Include content from [config_options.txt](../config_options.txt)
```{include} ../config_options.txt
    :start-after: <!-- config group storage_volume_lvm-common start -->
    :end-before: <!-- config group storage_volume_lvm-common end -->
```

[^*]: {{snapshot_pattern_detail}}

ローカルのストレージプールドライバーでストレージバケットを有効にし、 S3 プロトコル経由でアプリケーションがバケットにアクセスできるようにするには{config:option}`server-core:core.storage_buckets_address`サーバー設定を調整する必要があります。

% Include content from [config_options.txt](../config_options.txt)
```{include} ../config_options.txt
    :start-after: <!-- config group storage_bucket_lvm-common start -->
    :end-before: <!-- config group storage_bucket_lvm-common end -->
```
