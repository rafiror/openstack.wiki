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
LOG_COLOR=False
```

* LOGFILE : Devstack実行時に吐出されるログを保存するファイルを指定します
* LOGDAYS : ログを保存する期間を指定します。指定した期間を超えたログは削除されます
* SCREEN_LOGDIR : 各サービスはscreen上で実行されますが、各サービスが実行中に出力した内容をログとして保存するディレクトリを指定します。これを指定しないとログを容易に見ることが難しくなりますので、必ず指定しましょう
* LOG_COLOR : デフォルトはTrueで、ログに色をつける指定ができます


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
この設定を分散ノード上のlocalrcでのみ設定する。サービスのホストとなるノードでは設定の必要ない。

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
また、メインであるOpenStackのコンポーネントたちに比べて、Devstackはバグの修正活動が活発ではない印象を持っています。  
バグ報告はあるが修正のコードはない、修正コードはpushされているがレビューされない、という状態で放置されているものも多いように思います。  

## 動かないDevstackを動かしてみる

さて、では実際に先ほど紹介したlocalrcを使ってDevstackを動かしてみましょう。  
OSはUbuntu 12.04.3 LTSを使います。  
言語設定は英語、デフォルトでインストールしたパッケージはSSHのみです。  
マルチノードも出来ますが、需要の多そうなオールインワンモデルのほうを試してみます。  
ちなみに、マルチノード構成だとnoVNCが使えないです…バグ報告はありますがコードはマージされていないようです。

基本は上記のlocalrcを使いますが、時間節約とHDD節約のため、HeatとCeilometerは外しました。  
またIcehouse-1ではなくstable/havanaをブランチとして指定しました。  
ホストマシンのネットワーク設定も参考に下記に示します。  
eth0はインターネット用のインターフェイス、eth1がOpenStackが主に利用するインターフェイス、  
eth2はOpenStack内のリソースと外部NW間の通信用のインターフェイスです。  
ただし、このままではeth2はovsブリッジに接続されませんので、  
Devstackが終了した後に`ovs-vsctl add-port br-ex eth2`を実行しましょう。

```
auto eth0
iface eth0 inet dhcp

auto eth1
iface eth1 inet static
 address 192.168.1.51
 netmask 255.255.255.0

auto eth2
iface eth2 inet manual
 up ifconfig $IFACE 0.0.0.0 up
 down ifconfig $IFACE down
```

さて、では実際に動かしてみると…はい、一度目のエラーです。

```
glance --os-auth-token token --os-image-url http://192.168.1.51:9292 image-create --name cirros-0.3.1-x86_64-uec-kernel --is-public True --container-format aki --disk-format aki
 ++ read data
 Request returned failure status.
 HTTPInternalServerError (HTTP 500)
```

どうやらglance-apiが動いてないようです。  
早速解析しようとしたのですが、Devstackのブランチをmasterで実行していたことに気づいたので、  
まずはDevstackのブランチをstable/havanaにして再実行。

```
+ echo 'Error: Service q-agt is not running'
Error: Service q-agt is not running
+ '[' -n /opt/stack/status/stack/q-agt.failure ']'
+ echo 'More details about the above errors can be found with screen, with ./rejoin-stack.sh'
```

はい、止まりました。先ほど停止した場所は抜けたようですが、お次はneutron-openvswitch-agentのようです。  
screenのログを見ると下記のようなエラーを吐いていました。

```
ERROR neutron.plugins.openvswitch.agent.ovs_neutron_agent [-] Failed to create OVS patch port. Cannot have tunneling enabled on this agent, since this version of OVS does not support tunnels or patch ports. Agent terminated!
```

つまり、Ubuntu 12.04.3のOVSは古いからバージョン上げろよ！ってことですね。  
さすがにOVSのバージョンを上げることをDevstack入門を読んでいる人にはオススメできないので、  
Ubuntu 13.10を使う方針に切り替えます。今度は初めからDevstackのブランチをstable/havanaにセット。

また、どっかで詰まるんだろうなーと思ってたら、
```
stack.sh completed in 738 seconds.
```

一発終了…screenのログにもエラーは吐かれてない。そんな、ばかな…。  
と思ったら、WebGUIにアクセスしようとしてハマった。  
403が返ってくる。horizonのログを見ると下記のようなエラーが…。

```
client denied by server configuration: /opt/stack/horizon/openstack_dashboard/wsgi/django.wsgi
```

調べてみると[バグ報告](https://bugs.launchpad.net/devstack/+bug/1243075)が上がっていた。  
masterには修正がマージされているようだけど、stable/havanaにはバックポートされていない。  
仕方ないので`/etc/apache2/sites-available/horizon.conf`を下記のように修正してapache2を再起動。

```
<Directory /opt/stack/horizon/>
      Options Indexes FollowSymLinks MultiViews
      Require all granted
      AllowOverride None
      Order allow,deny
      allow from all
      
  </Directory>
```

WebGUIにもアクセスできるようになり、大丈夫そう？  
いやいや、そんな甘いことはない。Neutronがご機嫌斜めに…。  
リソースの取得は出来るけど、リソースを作ることが出来ない…なんだこれは。  
タイムアップも近づいてきていたので、一度Devstackを止めて再度実行。  
先ほど設定した項目はクリアされるので、stack.sh自体は無事に終わると思いきや。

```
++ neutron net-create --tenant_id 2be8a3bd46c641edb563ec759746bd0c private
++ grep ' id '
++ get_field 2
++ read data
```

ここでneutronからの応答を待ち続ける。  
先ほどの現象が直っていない？screen-q-svc.logを見ると下記のようにrabbitmqに接続してログが止まっている。  
rabbitmq周りで何か問題があったのか？

```
INFO neutron.openstack.common.rpc.common [-] Connected to AMQP server on localhost:5672
```

うーん、もうちょっと調べたいけど時間切れ！  
結論、**やっぱりDevstackは動かない**。

### 追記
rabbitmqがうまく動かなかったのは、ホストマシンのディスク容量が原因でした。
ディスク容量が極端に少ないとrabbitmqがうまく動作しません。
数G程度は空きを確保しておかないとOpenstackやその周りのシステムログでディスクを思いがけず圧迫していることがあるので気をつけましょう。

# まとめ

入門というタイトルを冠しておきながら、動かないという酷い記事なってしまい申し訳ありません。  
この記事で伝えたかったことは、**私のDevstackに対する闇**、というわけではなくDevstackに対する基本的な理解と  
実際に使う際に出る問題に対して各種logや[launchpad](https://bugs.launchpad.net/devstack/+bugs)を活用すれば、ちゃんと動きますよ、ということだったんです。  
結果的に動きませんでしたけど。まさか本当に動かないとは…。

本当はもっとDevstackのことで伝えたいことがあるので、適時このWikiは更新していくようにします。
