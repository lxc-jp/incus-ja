(network-routed)=
# routedネットワーク

<!-- Include start routed intro -->
routedネットワークはインスタンスをホストにNIC毎の仮想デバイスで接続し、共有のブリッジやレイヤー2のセグメント無しにインスタンスのアドレスをルーティングします。
<!-- Include end routed intro -->

`routed`ネットワークはインスタンスを{ref}`routed NIC <nic-routed>`で接続する際に使うプリセットを指定できます。
この場合、インスタンスのNICは設定の詳細を全く知らなくても、単に`network`オプションを接続先のネットワークに設定できます。

ネットワークに接続したNICはIPファミリー毎に1つのアドレスを持つことができます。アドレスはネットワークの`ipv4.subnets`と`ipv6.subnets`の範囲内である必要があります。
それらのNICには`ipv4.routes`、`ipv6.routes`、`ipv4.host_address`、`ipv6.host_address`は設定できません。もし設定できるとサブネットの外側のアドレスを取得できてしまうからです。
稼働中のインスタンスがネットワークを使用している間は、ネットワークの`parent`、`vlan`、`vrf`は変更できません。

(network-routed-addresses)=
## アドレスの割り当て

ネットワークに接続するNICは`ipv4.address`や`ipv6.address`を設定する必要はありません。
ネットワークがサブネットを持つファミリーのアドレスをNICが持たない場合、インスタンスの起動時にそれらのサブネットの最初の空きアドレスをIncusが割り当てます。
アドレスはインスタンスの`volatile.<name>.ipv4.address`と`volatile.<name>.ipv6.address`キーに記録され、再起動やマイグレーションの際も維持され、NICあるいはインスタンスが削除されるときに解放されます。
インスタンスのコピーは新しいアドレスを取得します。

Incusは`/31`より大きなIPv4サブネットのネットワークとブロードキャストアドレス、IPv6サブネットのsubnet-router anycast address （最初のアドレス）、他のrouted NICで使われているアドレス、ホストで設定されているアドレスを割り当てることはありません。
割り当て済みのアドレスを含まなくなるようにネットワークのサブネットが変更された場合、新しいアドレスが次回の起動時に割り当てられます。
各アドレスは1つのNICでのみ使えます：設定されたアドレスが他のNICで使われている場合インスタンスは起動しません。これは他のNICに動的に割り当てられているアドレスも含みます。
例えば、スナップショット復元した後など、他のNICが一時的に取得した割り当て済みのアドレスは次回の起動時に置き換えられます。
設定されたアドレスは標準的な形式で書かれる必要があります。

(network-routed-dhcp)=
## 仮想マシンでDHCPを使う

コンテナはIncusにより直接アドレスとゲートウェイを設定されます。
一方、仮想マシンは自身で設定を行う必要があります。

手動や`cloud-init`でこれを行う必要があるのを回避するため、routedネットワークはそれに接続する仮想マシンのNICに対してDHCPサーバーを動かします：

- IPv4では、`/32`のサブネットマスクのNICのIPv4アドレスとホスト側のゲートウェイアドレス（デフォルトでは`169.254.0.1`）をon-linkのデフォルトゲートウェイとして配布します。
- IPv6ではホスト側のゲートウェイアドレス（デフォルトでは`fe80::1`）からルーター広告を送り、DCHPv6で`/128`のNICのIPv6アドレスを配布します。
  アドレスを含む`ipv6.subnets`はoff-linkでSLAAC無しとして広告されますので、すべてのトラフィックはゲートウェイを通ります。
  これを広告するために、ホスト側のインターフェースもsubnet-router anycastアドレス（サブネットの最初のアドレス）を受け取ります。このアドレスはNICでは使えません。

DHCPサーバーはNICが`ipv4.gateway=auto`あるいは`ipv6.gateway=auto`を（link-local `ipv6.host_address`と共に）使うことを要求し、ファミリー毎に`ipv4.dhcp=false`と`ipv6.dhcp=false`で無効にできます。

`vrf`を使用する際は、ホストは`net.ipv6.conf.all.forwarding=1`を設定するのが良いです（IPv6のルーティングでも必要になるため）。そうしなければVRFインターフェースはルーター広告からデフォルトルートを得るからです。

(network-routed-options)=
## 設定オプション

現状では`routed`ネットワークタイプでは以下の設定キーネームスペースがサポートされます：

- `user` (free-form key/value for user metadata)

```{note}
{{note_ip_addresses_CIDR}}
```

`routed`ネットワークタイプでは以下の設定オプションが使えます：

% Include content from [config_options.txt](../config_options.txt)
```{include} ../config_options.txt
    :start-after: <!-- config group network_routed-common start -->
    :end-before: <!-- config group network_routed-common end -->
```

### IPv4オプション

% Include content from [config_options.txt](../config_options.txt)
```{include} ../config_options.txt
    :start-after: <!-- config group network_routed-ipv4 start -->
    :end-before: <!-- config group network_routed-ipv4 end -->
```

### IPv6オプション

% Include content from [config_options.txt](../config_options.txt)
```{include} ../config_options.txt
    :start-after: <!-- config group network_routed-ipv6 start -->
    :end-before: <!-- config group network_routed-ipv6 end -->
```
