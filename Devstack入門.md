# Devstackについて

[Devstack](http://docs.openstack.org/developer/devstack/)はOpenStackを簡単にデプロイするためのツールです。  
Bashで書かれており、対応OSはUbuntu、Fedora、RHELなどがあります。

# なぜDevstackか？
以前はOpenStackをデプロイするならDevstackを使うのがデファクトでしたが、現在は様々なデプロイツールをOpenStackに対応させようとしている人たちがいるため、必ずしもDevstackを使う必要はありません。例えば、puppet、chef、ansible、jujuなどがあります。それらのツールと大きく違う点はDevstackはOpenStackの公式デプロイツールという点です。DevstackはOpenStackのCIにも使われており、すべてのパッチは一度はDevstackでデプロイされた環境で動いていることになります。そのため、開発者も自分たちの提案したコードがDevstackでデプロイされた環境で動くことを常に意識しており、stableブランチだけでなくmasterブランチのデプロイも可能です。逆にその他のデプロイツールは、stableブランチなどには対応していますが、masterでは動かないことが多いです。また、他のデプロイツールと比べてシェルスクリプトで書かれているため可読性が高いという点も利点です。  

前置きは以上になりますが、一つ大事なことをはじめに言っておきます、  
**「Devstackがまともに動くことを期待しないでください」**

# Devstackを動かす

## Devstackを動かすためのマシンスペック

- CPU: 2コア
- メモリ: 4GB以上
- ストレージ：15GB以上
- ネットワーク: 2NIC以上（内部NWと外部NW用）

## Devstack実行
Devstackを動かすのは非常に簡単です。  
公式ページにある通り、下記のコマンドを実行すればDevstackは動きます。

```
git clone https://github.com/openstack-dev/devstack.git
cd devstack; ./stack.sh
```

停止は下記コマンド。

```
$ cd devstack; ./unstack.sh
```

Devstackを再起動させるのに rejoin-stack.sh というスクリプトを叩くのも良いですが、だいたい思い通りには動いてくれないので使うのはやめて、後で紹介する OFFLINE=True という設定で stack.sh を再実行しましょう。

Devstackを動かす上で重要になるのが、[local.conf](http://docs.openstack.org/developer/devstack/configuration.html#local-conf)というファイルです。このファイルに基本的な情報を記述してDevstackディスレクトリ直下に配置して動かす必要がありますが、デフォルトでは存在しません。Devstackを動かす前に必ずこのファイルを作って適切な設定を書いておきましょう。以前は localrc というファイルに記述していましたが、現在はlocal.confがデフォルトです。ただし、現在の実装では同じディレクトリにlocalrcが存在する場合、localrcの設定が優先されるので気をつけましょう。

## local.conf
local.confに設定する基本的な項目はそれほど多くありません。すべての設定はDevstack内でデフォルト値を持っており、極端に言えば何も設定せずとも動くことは動きます。ただ、自分の環境ややりたいことに合わせて設定を書き換える際は情報が乏しいので注意が必要です。ドキュメントも以前よりは充実してきましたが、最終的にはソースを読まなければいけません。

私が普段使っているlocalrcはこんな感じです。