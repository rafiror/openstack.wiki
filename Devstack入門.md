# Devstackについて

[Devstack](http://devstack.org)はOpenStackを簡単にデプロイするためのツールです。  
以前はOpenStackをデプロイするならDevstackを使うのがデファクトでしたが、  
現在は様々なデプロイツールをOpenStackに対応させようとしている人たちがいるため、必ずしもDevstackを使う必要はありません。
ただ、新しい機能などがマージされるときは、まずはDevstackで使えるようにするという流れは残っているので、  
開発者やそれに近い人達はDevstackを使いこなす必要があります。  
前置きは以上になりますが、一つ大事なことをはじめに言っておきます、  
**「Devstackがまともに動くことを期待しないでください」**

# Devstackを動かす

Devstackを動かすのは非常に簡単です。  
公式ページにある通り、gitコマンドでDevstackのソースをダウンロードします。

```
git clone https://github.com/openstack-dev/devstack.git
```

そして、下記のコマンドを実行すればDevstackは動きます。  

```
cd devstack; ./stack.sh
```

**まぁこれで普通に動けば苦労しないんですけどね。**  
Devstackを動かす上で重要になるのが、[localrc](http://devstack.org/localrc.html)というファイルです。  
このファイルに基本的な情報を記述してDevstackディスレクトリ直下に配置して動かす必要がありますが、デフォルトでは存在しません。  
Devstackを動かす前に必ずこのファイルを作って適切な設定を書いておきましょう。

## localrc
localrcに設定する基本的な項目はそれほど多くありません。  
サンプルも`samples/localrc`にありますので、参考にできます。  
ただ、設定する項目に関する情報が乏しいですので、ある程度解説します。  
基本的じゃない項目についても様々な設定が可能ですが、ドキュメントはまとめられてないのでソースを読みましょう…。

私が普段使っているlocalrcはこんな感じです。

```
HOST_IP=192.168.1.1
DEST=/opt/stack

ADMIN_PASSWORD=password
MYSQL_PASSWORD=password
RABBIT_PASSWORD=password
SERVICE_PASSWORD=password
SERVICE_TOKEN=token

disable_service n-net
enable_service q-svc
enable_service q-agt
enable_service q-dhcp
enable_service q-l3
enable_service q-meta
enable_service neutron
enable_service ceilometer
enable_service q-fwaas
enable_service q-lbaas
ENABLED_SERVICES+=,heat,h-api,h-api-cfn,h-api-cw,h-eng

LOGFILE=/opt/stack/logs/stack.sh.log
LOGDAYS=1
SCREEN_LOGDIR=$DEST/logs/screen

NOVA_BRANCH=refs/tags/2014.1.b1
GLANCE_BRANCH=refs/tags/2014.1.b1
KEYSTONE_BRANCH=refs/tags/2014.1.b1
HORIZON_BRANCH=refs/tags/2014.1.b1
CINDER_BRANCH=refs/tags/2014.1.b1
NEUTRON_BRANCH=refs/tags/2014.1.b1
CEILOMETER_BRANCH=refs/tags/2014.1.b1
HEAT_BRANCH=refs/tags/2014.1.b1

FIXED_RANGE=10.0.0.0/24
NETWORK_GATEWAY=10.0.0.1
FLOATING_RANGE=172.24.1.0/24
PUBLIC_NETWORK_GATEWAY=172.24.1.1

ENABLE_TENANT_TUNNELS=True
PHYSICAL_NETWORK=physnet1
OVS_PHYSICAL_BRIDGE=br-ex
```

では、細かく見ていきましょう。

```
HOST_IP=192.168.1.1
DEST=/opt/stack

ADMIN_PASSWORD=password
MYSQL_PASSWORD=password
RABBIT_PASSWORD=password
SERVICE_PASSWORD=password
SERVICE_TOKEN=token
```

* HOST_IP : Devstackを動かしているマシンのIPアドレスを指定します
* DEST : OpenStackのソースをダウンロードする場所を指定します。デフォルト値で`/opt/stack`が指定されます
* ADMIN_PASSWORD : OpenStackでは"ADMINユーザ"と"ADMINではないユーザ"の二通りに別れるのですが、DevstackがOpenStackの資源を作る際に利用するADMINユーザのパスワードを指定します
* MYSQL_PASSWORD, RABBIT_PASSWORD : Mysql, Rabbitmqにログインするためのパスワードを指定します
* SERVICE_PASSWORD : 各サービスはKeystoneによる認証を利用するために、サービス自体をKeystoneに登録します。その際に用いるパスワードを指定します
* SERVICE_TOKEN : Keystoneを利用する際に使います


では、次です。どのようなサービスを利用するのかを指定します。

```
disable_service n-net
enable_service q-svc
enable_service q-agt
enable_service q-dhcp
enable_service q-l3
enable_service q-meta
enable_service neutron
enable_service ceilometer
enable_service q-fwaas
enable_service q-lbaas
ENABLED_SERVICES+=,heat,h-api,h-api-cfn,h-api-cw,h-eng
```

* disable_service : 利用しないサービスを指定します。ここではNW周りはNeutronを使うのでnova-networkは使わないという指定をしています
* enable_service : 利用するサービスを指定します。ただし、デフォルトで基本的なサービスはenableとなっています。現状でデフォルトで利用する設定になっているサービスは下記になります。

```
ENABLED_SERVICES=g-api,g-reg,key,n-api,n-crt,n-obj,n-cpu,n-net,n-cond,cinder,c-sch,c-api,c-vol,n-sch,n-novnc,n-xvnc,n-cauth,horizon,rabbit,tempest,mysql
```

上記を見てわかるとおり、`ENABLED_SERVICES=*`というような書き方でもサービスを指定できます。


次はログに関する設定です。

```
LOGFILE=/opt/stack/logs/stack.sh.log
LOGDAYS=1
SCREEN_LOGDIR=$DEST/logs/screen
```

* LOGFILE : Devstack実行時に吐出されるログを保存するファイルを指定します
* LOGDAYS : ログを保存する期間を指定します。指定した期間を超えたログは削除されます
* SCREEN_LOGDIR : 各サービスはscreen上で実行されますが、各サービスが実行中に出力した内容をログとして保存するディレクトリを指定します。これを指定しないとログを容易に見ることが難しくなりますので、必ず指定しましょう


次はブランチの指定になります。

```
NOVA_BRANCH=refs/tags/2014.1.b1
GLANCE_BRANCH=refs/tags/2014.1.b1
KEYSTONE_BRANCH=refs/tags/2014.1.b1
HORIZON_BRANCH=refs/tags/2014.1.b1
CINDER_BRANCH=refs/tags/2014.1.b1
NEUTRON_BRANCH=refs/tags/2014.1.b1
CEILOMETER_BRANCH=refs/tags/2014.1.b1
HEAT_BRANCH=refs/tags/2014.1.b1
```

基本的には上記のように`*_BRANCH`にブランチ名を指定します。
ブランチをstable/havanaにしたければ、
```
NOVA_BRANCH=stable/havana
```

タグ（下記はIcehouse-1）で指定したければ、
```
NOVA_BRANCH=refs/tags/2014.1.b1
```


次は仮想NWの設定です。  
Devstackは動かすとある程度のリソースを自動で作ってくれます。  
その際にVM間のネットワークと外部接続用のネットワークを作ってくれるので、そのアドレスを指定するものです。
```
FIXED_RANGE=10.0.0.0/24
NETWORK_GATEWAY=10.0.0.1
FLOATING_RANGE=172.24.1.0/24
PUBLIC_NETWORK_GATEWAY=172.24.1.1
```

* FIXED_RANGE : VM間の内部NWアドレスを指定します
* NETWORK_GATEWAY : VM間の内部NWのゲートウェイアドレスを指定します
* FLOATING_RANGE : 外部接続用のNWアドレスを指定します。ここで指定したセグメントでOpenStackのリソースは外部と通信します
* PUBLIC_NETWORK_GATEWAY : 外部接続用のゲートウェイアドレスを指定します。ホストマシンに作られる外向けのブリッジ(br-ex)に指定されるアドレスになります


次は個人的な設定項目になります。  
私は普段、GREで仮想NWを構築するようにしており、その際に用いる設定です。

```
ENABLE_TENANT_TUNNELS=True
PHYSICAL_NETWORK=physnet1
OVS_PHYSICAL_BRIDGE=br-ex
```

* ENABLE_TENANT_TUNNELS : 仮想NWとしてGREを使うように指定します
* PHYSICAL_NETWORK : 外部NWを識別するために用います
* OVS_PHYSICAL_BRIDGE : ホストマシンにOVSを使ってブリッジを作成しますが、その際のブリッジ名になります

ここまで解説した内容でだいたい基本的なDevstackの設定は網羅できたかと思います。  
ただ、ここに収まらない設定もいくつかありますので紹介します。

### localrc Tips
* RECLONE : デフォルトはFalseになっており、stack.shを実行した際に指定ディレクトリにすでにOpenStackのソースが存在すると再ダウンロードはしません。これをTrueにすることで最新のソースを取得するようになります
* no_proxy : プロキシ設定をしているマシンでDevstackを実行すると自身へのcurlコマンド等でプロキシを無効にしなければならないものがあります。プロキシ設定をしている人は`no_proxy=${HOST_IP},localhost,127.0.0.1`というような設定にしておきましょう
* OFFLINE : これはオフライン環境用の設定でデフォルトはFalseです。TrueにすることでDevstackがパッケージの更新などでネット接続をすることを防ぎます
* GIT_BASE : 最近になってgithubへのアクセスがhttpsからsshに指定が変わりました。プロキシ等でsshが抜けれないという人は`GIT_BASE=https://github.com`のように指定すればhttpsでソースを取得できます
* NOVA_REPO,NEUTRON_REPO,CINDER_REPO,etc : デフォルトではOpenStack公式のレポジトリからソースをダウンロードしますが、ここに任意のレポジトリのURLを指定すれば、そのレポジトリからソースをダウンロードしてくれます

最後にマルチノードでOpenStackを構成した際の設定が下記になります。　　
下記の設定を分散ノード上のlocalrcで設定する。サービスのホストとなるノードでは設定の必要ない。

```
MULTI_HOST=1
SERVICE_HOST=192.168.1.1
MYSQL_HOST=$SERVICE_HOST
RABBIT_HOST=$SERVICE_HOST
```

* MULTI_HOST : マルチノード構成であることを示すフラグになります
* SERVICE_HOST : 各サービスのホストとなるマシンのIPアドレスを指定する
* MYSQL_HOST,RABBIT_HOST : Mysql, RabbitmqのIPアドレスを指定する


# Devstackは動かない

さて、本日の**メイントピック**です。  
世の中のあらゆるOpenStackerは必ず一度は通る道、人によっては（私は）Devstackを動かすときには毎回通る道です。  
ただし、ここで注意しないといけないことは、Devstack自体が悪いわけではないことが多いということです。  
OpenStackはオープンコミュニティで毎日のようにmasterにコードがマージされます。  
そのような中ではデグレなど日常茶飯事、デグレがデグレを呼び、デグレ地獄に陥ります。  
Stableだったら大丈夫？甘いです。それで動けば苦労しないです。  
という酷いことを言っていますが、最近は安定してきたように思いますので、そこまで酷い事態にはならないことが多いです。  