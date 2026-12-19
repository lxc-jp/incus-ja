(authorization)=
# 認可

Unix ソケットで Incus とやり取りする際、`incus-admin`グループのメンバーは Incus API へのフルアクセスを得ます。
一方、`incus` グループのみのメンバーはそのユーザーに割り当てられた単一のプロジェクトに制限されます。

ネットワーク越しに Incus とやり取りする際は（手順は{ref}`server-expose`参照）、さらに認証しユーザーアクセスを制限できます。
以下の 3 つの認可の方法がサポートされます:

- {ref}`authorization-tls`
- {ref}`authorization-openfga`
- {ref}`authorization-scriptlet`

デフォルトでは、リクエストに使われる方法はクライアントの認証プロトコルによって自動的に決定されます。異なるクライアントの種別が異なる方法で処理されるようにカスタマイズできます。{ref}`authorization-client-routing`を参照してください。

`exec`やコンソールセッションのような長時間のオペレーションは30秒ごとに現在のパーミションでチェックされます。
リクエストの依頼者が必要なパーミッションを持たなくなった場合はオペレーションはキャンセルされますが、認可チェック自体が失敗した場合、例えばOpenFGAサーバーに到達できなくなった場合は、キャンセルされません。

(authorization-tls)=
## TLS 認可

Incus はネイティブで {ref}`authentication-trusted-clients` を 1 つまたは複数のプロジェクトに制限することをサポートします。
クライアント証明書が制限される際、クライアントはまたグローバルな設定変更やアクセス可能なプロジェクトの設定（限度や制約）の変更も行えません。

アクセスを制限するには、[`incus config trust edit <fingerprint>`](incus_config_trust_edit.md) を使用します。
`restricted`キーを`true`に設定し、クライアントのアクセスを制限するプロジェクトのリストを指定します。
プロジェクトのリストが空の場合、クライアントはどのプロジェクトへのアクセスも許可されません。

デフォルトでは、制限付きTLS証明書で認証するクライアントにはこの認可の方法が使われます。
一方、非制限の証明書を使うクライアントはフルアクセスを許可されます。
これらは両方変更できます。{ref}`authorization-client-routing`を参照してください。

(authorization-openfga)=
## Open Fine-Grained Authorization (OpenFGA)

Incus は [{abbr}`OpenFGA (Open Fine-Grained Authorization)`](https://openfga.dev) との統合をサポートします。
この認可の方法はきめ細かく設定ができます。
例えば、ユーザーアクセスを単一のインスタンスに制限するのに使えます。

OpenFGA を認可に使うには、あなた自身で OpenFGA サーバーを設定し稼働させる必要があります。
Incus は OpenFGA サーバーに接続し、{ref}`openfga-model` を書き込み、以降の全てのリクエストへの認可をこのサーバーに問い合わせます。

Incusでこの認可の方法を有効にするには、[`authorization.openfga.*`](server-options-authorization)サーバー設定オプションを設定してください。
OpenFGAを有効にするためにはすべてのオプションの設定が必要です。しかし、認可モデルを自身で作成する必要はありません。認証されたユーザーだけを許可するような初期設定タプル`server:incus#authenticated@user:*`を含む認可モデルをIncusが生成します。

```{warning}
`authorization.openfga.*`オプションを設定してもOpenFGAが使えるようになるだけです。
これだけではリクエストがOpenFGAで認可されるようにはなりません。

`authorization.client.*`オプションでOpenFGAにルーティングされるクラスのクライアントだけがOpenFGAで認可されます。{ref}`authorization-client-routing`を参照してください。
```

(openfga-model)=
### OpenFGA モデル

OpenFGA では、特定の API リソースへのアクセスはユーザーとそのリソースの関連によって決定されます。
これらの関連は [OpenFGA 認可モデル](https://openfga.dev/docs/concepts#what-is-an-authorization-model)で決まります。
Incus の OpenFGA 認可モデルは API リソースを他のリソースとの関連とユーザーやグループのそのリソースへの関連に基づいて記述します。

```{literalinclude} ../internal/server/auth/driver_openfga_model.openfga
:language: none
```

(openfga-security-tags)=
### セキュリティータグ

インスタンスは`security.tags`設定キーにカンマ区切りのタグを設定することでタグ付けできます。
Incusは自身の認可の決定にこれらのタグは使いません。
代わりに、各タグはサーバーに関連した`security_tag`オブジェクトとしてOpenFGA内で公開され、タグを保持する各インスタンスに`tag`リレーションを保持します（例えば、`security_tag:pci tag instance:default/web1`）。
これによりOpenFGAストアーに直接アクセスする外部ツールにタグを見せることができます。

```{important}
ホストへのルート権限を信頼して与えられないユーザーに対しては以下の関連は許可すべきではありません:

- `server -> admin`
- `server -> operator`
- `server -> can_edit`
- `server -> can_create_storage_pools`
- `server -> can_create_projects`
- `server -> can_create_certificates`
- `certificate -> can_edit`
- `storage_pool -> can_edit`
- `project -> admin`

他の関連は許可しても構いません。
しかし、適切な{ref}`project-restrictions`を適用する必要があります。
```

完全な Incus の OpenFGA の認可モデル `internal/server/auth/driver_openfga_model.openfga` 内で定義されます:

(authorization-scriptlet)=
## 認可スクリプトレット

Incusはきめ細やかな認可を管理するスクリプトレットの定義をサポートします。これにより外部ツールに依存することなく詳細な認可のルールを書くことができます。

```{warning}
`authorization.scriptlet`を設定してもスクリプトレットが利用可能になるだけです。
これだけではリクエストがスクリプトレットで認可されるわけではありません。

`authorization.client.*`オプションでスクリプトレットにルーティングされるクラスのクライアントだけがスクリプトレットで認可されます。{ref}`authorization-client-routing`を参照してください。
```

認可スクリプトレットを使うためには、`authorization.scriptlet`サーバー設定オプションに`authorize`という関数を実装するスクリプトレットを書きます。この関数は3つの引数を取ります:

- `details`：以下のアトリビュートを持つ読み取り専用オブジェクト
   - `Username`: ユーザー名あるいは証明書のフィンガープリント
   - `Protocol`: 認証プロトコル
   - `IsAllProjectsRequest`: リクエストがすべてのプロジェクトに対してされるかどうか
   - `ProjectName`: プロジェクト名
   - `Chain`: 切り分けられたx509証明書の単一エントリーのリスト形式のクライアント自身の証明書
   - `Certificate`: データベースに保管される証明書データ
   - `Claims`: 辞書形式のバリデーションされたOIDCトークンクレーム（非OIDCクライアントでは空）
   - `URL`：のクライアントリクエストURLを保持（`<path>?<query>`）
   - `Path`：クライアントにリクエストされたAPIパスを保持
   - `Query`：クエリパラメーターのディクショナリーを保持（注意：値は単一の文字列ではなく文字列のリスト）
   - `Method`：リクエストに使われたHTTPメソッドを保持
- `object`：ユーザーが認可をリクエストする対象のオブジェクト
- `entitlement`：ユーザーが希望する認可レベル

この関数はユーザーが対象のオブジェクトに指定の認可レベルでアクセスできるかできないかを示すBooleanの値を返す必要があります。

さらに、アクセスAPIを使ってユーザーが一覧表示できるように、2つのオプショナルな関数を定義できます:

- `get_instance_access`：2つの引数（`project_name`と`instance_name`）を取り、指定のインスタンスにアクセスできるユーザー一覧を返す
- `get_project_access`：1つの引数（`project_name`）を取り、指定のプロジェクトにアクセスできるユーザー一覧を返す

(authorization-sensitive-config)=
## 機密情報の設定キー

インスタンスとプロファイルの一部の設定キーはパスワードやトークンなどの機密情報を持ちます：

- `cloud-init.*`
- `environment.*`
- `systemd.credential.*` and `systemd.credential-binary.*`
- `user.*`

インスタンスやプロファイルを参照することを許可されている（`can_view`）だけではこれらのキーを見るには十分ではありません。
これらのキーはそのインスタンスやプロファイルに対して`can_view_sensitive`あるいは`can_edit`の権限も持つクライアントにのみ返されます。

それ以外のクライアントには、これらのキーは、あたかも存在しなかったかのように、インスタンスとインスタンススナップショットでは`config`と`expanded_config`から、プロファイルでは`config`から削除されます。
これは単一のオブジェクトやリストにも同様に適用され、`filter`パラメーターを通してこれらのキーをマッチさせることもできません。
他の設定キーとデバイスは常に返されます。

データそのものを取得するには`can_view`よりさらに権限が必要です。
インスタンスをコピーあるいは公開したり、NVRAMを読んだり、カスタムボリュームをコピーしたり、カスタムボリュームをインスタンスに接続するには、そのインスタンスやボリュームに対して`can_edit`が必要です。

これがどのように適用されるかは認可の方法に依存します：

- {ref}`authorization-tls`: クライアントは参照可能なインスタンスとプロファイルの機密情報のキーを常に受け取ります。
- {ref}`authorization-openfga`: `viewer`リレーション（あるいはそれ以上）を持つクライアントには`can_view_sensitive`の許可が与えられるため、既存のユーザーは従来どおりすべてを閲覧できます。
  機密情報のキーを除いた参照権限を与えるには、`viewer`リレーションではなくインスタンスまたはプロファイルに直接`can_view`を割り当ててください。
- {ref}`authorization-scriptlet`: スクリプトレットは`instance`または`profile`オブジェクトに`can_view_sensitive`を求められます。
  `True`を返さないスクリプトレットはオブジェクトを編集できないクライアントには機密情報のキーを隠します。

```{note}
インスタンスの設定はプロファイルから展開されます。
インスタンスの展開された設定内の機密情報のキーは、それらの元のプロファイルへのアクセスとは無関係に、インスタンス単体で制御されます。
```

(authorization-client-routing)=
## クライアントのルーティング

1つ以上の認可の方法を同時にロードできます。各リクエストはクライアントの認証クラスに基づいて、それらの認可の方法の1つにルーティングされます。これはクライアントクラス毎に1つの`authorization.client.*`サーバー設定オプションで制御されます：

- `authorization.client.unix`: Unixソケット越しに接続するローカルクライアント
- `authorization.client.tls`: 非制限の証明書を使うクライアント
- `authorization.client.tls-restricted`: 制限付き（プロジェクト制限）クライアント証明書を使うクライアント
- `authorization.client.oidc`: OIDC認証のクライアント
- `authorization.client.default`: 上記のいずれのクラスでもないクライアント

クラスターメンバーが相互に送るリクエストはこれらのオプションに影響されません。

各オプションは以下の値のいずれか1つを受け付けます：

- `allow`: 無条件にアクセスを許可
- `deny`: 無条件にアクセスを拒否
- `tls`: {ref}`authorization-tls`を使う。`authorization.client.tls-restricted`の場合のみ有効
- `openfga`: {ref}`authorization-openfga`を使う
- `scriptlet`: {ref}`authorization-scriptlet`を使う

クラス毎のオプションは未設定時は`authorization.client.default`にフォールバックします。
それも未設定な場合、以下の組み込みのルーティングが適用されます：

| クライアントクラス | 組み込みのルート |
|--------------------|------------------|
| `unix`             | `allow`          |
| `tls`              | `allow`          |
| `tls-restricted`   | `tls`            |
| `oidc`             | `allow`          |
| `default`          | `deny`           |

このルーティングは固定です。

```{warning}
{ref}`authorization-tls`で説明されている証明書毎のプロジェクト制限はTLS認証だけで強制されます。

`authorization.client.tls-restricted`が`tls`以外に設定される場合、クライアント証明書のプロジェクトリストはもはや参照されず、制限付きの証明書が制限しているプロジェクト以外にもアクセスできてしまいます。
`tls`以外の値に設定するのは、想定している制限をその方法で再現できる場合のみにしてください。
```

```{warning}
`authorization.client.default`を設定する際は、明示的に設定されるクライアントクラスがすべて期待どおりに振る舞うことを確認してから、常に最後に設定するようにしてください。

各クラスに設定されるデフォルトが明示的に設定されていないと、1つの設定ミスがすべてのクライアントに影響します。`openfga`か`scriptlet`に設定してそれらが設定を間違えていたり到達できなかったり、あるいは`deny`に設定されていると、すべてのリモートのクライアントが拒否されます。

`root`ユーザーは、設定された認可方法に関係なく、Unixソケット超しにAPIでの操作が常に許可されます。これによりルーティング設定を間違えて締め出されたサーバーを復旧できます。
```

例えば、OpenFGAはOIDCクライアントを認可し、制限付きTLS証明書はTLS認可を使い続けるには以下のように設定します：

    incus config set authorization.client.oidc=openfga
    incus config set authorization.client.tls-restricted=scriptlet
