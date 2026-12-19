(instances-routed-nic-vm)=
# 仮想マシンに routed NIC を追加するには

インスタンスに {ref}`routed NIC デバイス <nic-routed>` を追加する際、link-local ゲートウェイ IP をデフォルトルートとして使用するようにインスタンスを設定する必要があります。
コンテナでは、これは自動的に設定されます。
仮想マシンでは、ゲートウェイは{ref}`マネージドのroutedネットワーク <network-routed>`によりDHCPで配布するか、`cloud-init`のような仕組みで手動で設定する必要があります。

(instances-routed-nic-vm-network)=
## マネージドのroutedネットワークを使う

マネージドのroutedネットワークはそれに接続するrouted NICの設定を提供し、各仮想マシンNIC用にDHCPサーバーを稼働しますので、仮想マシンはネットワーク設定を一切持つ必要がありません。

まず、インスタンスのアドレスを得るサブネットを持つネットワークを作ります：

    incus network create routed0 --type=routed parent=my-parent-network ipv4.subnets=192.0.2.0/24 ipv6.subnets=2001:db8::/64 dns.nameservers=192.0.2.53

このコマンドで、`my-parent-network`は親のネットワークで、サブネットは親のサブネットの一部です。
自身のrouted NICと同様に、親のネットワークはproxy ARP／NDPを有効にするように{ref}`設定する <nic-routed>`必要があります。
インスタンスのアドレスが別の方法でホストにルーティングされる場合、例えば{ref}`BGP <network-bgp>`でルーティングするなど、`parent`は指定不要です。

```{note}
クラスターでは、最初に各メンバーで`--target=<cluster_member>`フラグを指定してペンディングしたネットワークを作成し、各メンバーに応じた`parent`を設定する必要があります。{ref}`network-create-cluster`を参照してください。
```

次にインスタンスを初期化しネットワークに接続します：

    incus init images:debian/12 bookworm --vm
    incus config device add bookworm eth0 nic network=routed0

インスタンスが起動したら、Incusは各サブネットの最初の空きアドレスをインスタンスに割り当て、`volatile.eth0.ipv4.address`と`volatile.eth0.ipv6.address`に記録します。
代わりに特定のアドレスを使うには、NICにアドレスを設定してください。例えば`ipv4.address=192.0.2.2 ipv6.address=2001:db8::2`のように。

するとインスタンスを起動できます：

    incus start bookworm

インスタンスはDHCPでゲートウェイとネームサーバーとともに`/32`と`/128`のアドレスを取得します。
詳細は{ref}`network-routed-dhcp`を参照してください。

(instances-routed-nic-vm-cloud-init)=
## `cloud-init`でゲートウェイを設定する

`cloud-init` でゲートウェイを設定するには、まずインスタンスを初期化します:

    incus init images:debian/12 bookworm --vm

次に routed NIC デバイスを追加します:

    incus config device add bookworm eth0 nic nictype=routed parent=my-parent-network ipv4.address=192.0.2.2 ipv6.address=2001:db8::2

このコマンドでは、`my-parent-network` が親ネットワークで、IPv4 と IPv6 アドレスは親のサブネット内です。

次に `cloud-init.network-config` 設定キーを使ってインスタンスに `netplan` 設定を追加します:

    cat <<EOF | incus config set bookworm cloud-init.network-config=-
    network:
      version: 2
      ethernets:
        enp5s0:
          routes:
          - to: default
            via: 169.254.0.1
            on-link: true
          - to: default
            via: fe80::1
            on-link: true
          addresses:
          - 192.0.2.2/32
          - 2001:db8::2/128
    EOF

この `netplan` 設定は必要な {ref}`スタティックな link-local next-hop アドレス <nic-routed>`（`169.254.0.1` と `fe80::1`）を追加します。
これらのルートはそれぞれ `on-link` を `true` に設定します。するとルートがインターフェースに直接接続されるよう指定されます。
また routed NIC デバイス内でのアドレスも追加します。
`netplan` の詳細は [ドキュメント](https://netplan.readthedocs.io/en/latest/) を参照してください。

```{note}
この `netplan` 設定はネームサーバーを含んでいません。
インスタンス内で DNS を使うには、有効な DNS の IP アドレスを設定する必要があります。
ホストに `incusbr0` ネットワークがあれば、ネームサーバーは代わりにその IP を指定できます。
```

これでネットワークを開始できます:

    incus start bookworm

```{note}
インスタンスを輝度する前に、 proxy ARP/NDP を有効にするように {ref}`親のネットワークを設定した <nic-routed>` ことを確認してください。
```
