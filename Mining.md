
# POW Mining - POW 挖矿

_**NOTE:** Ensure your blockchain is fully synchronised with the main chain before starting to mine, otherwise you will not be mining on the main chain._

_**注意:** 在开始挖矿前请确保你的区块链已完全同步到主链的最新区块，否则无法保证在主链上挖矿。_


When you start up your pulsar node with `pulsar` it is not mining by default. To start it in mining mode, you use the `--mine` . The `-minerthreads` parameter can be used to set the number parallel mining threads (defaulting to the total number of processor cores). 

当启动pulsar节点时默认是没有开启挖矿的。为了开启挖矿模式，你可以使用参数 `--mine` 。 `-minerthreads` 参数可以用来设置并行挖矿线程的数量。 (默认为处理器核心数量). 


`pulsar --mine --minerthreads=4`

You can also start and stop CPU mining at runtime using the console. `miner.start` takes an optional parameter for the number of miner threads. 

你也可以使用控制台实时启动和停止CPU挖矿。 `miner.start` 可以接受挖矿线程的数量作为可选参数。 

```
> miner.start()
true
> miner.stop()
true
```

Note that mining for real pulsar only makes sense if you are in sync with the network (since you mine on top of the consensus block). Therefore the pulsar blockchain downloader/synchroniser will delay mining until syncing is complete, and after that mining automatically starts unless you cancel your intention with `miner.stop()`.

请注意只有与主网实时同步时才能挖到真正的pulsar。 (因此会在共识的区块之上挖矿)。 因此，pulsar区块链的downloader/synchroniser 将会延迟挖矿，直到同步已完成。 此后挖矿会自动启动，除非你使用命令 `miner.stop()`手动停止挖矿。


In order to earn pulsar you must have your **coinbase** address set. This coinbase defaults to your primary account. If you don't have an coinbase address, then `pulsar --mine` will not start up.

为了获得pulsar，你必须设置好 **coinbase** 地址。coinbase 默认为你的第一个账户地址。如果没有coinbase地址，`pulsar --mine` 将不会启动。

If there were no address in this node, you should create one, which would be set to coinbase automatically.

如果节点上没有地址，你需要先创建一个。这个地址将被自动设置为coinbase。

```
> personal.newAccount(PASSPHASE_STRING)
'0x............' (addr)
```

After you successfully mined some blocks, you can check the pulsar balance of your coinbase account. Now assuming your coinbase is a local account:

当你成功挖出一些区块之后，可以检查cosebase的pulsar余额。

```
> eth.getBalance(eth.coinbase).toNumber();
'128000000000000000000' 
```

In order to spend your earnings you will need to have this account unlocked.

如果想花费挖矿所得，需要先解锁这个账户。

```
> personal.unlockAccount(eth.coinbase)
Password
true
```

# POS Mining as a delegate miner - POS 挖矿(作为代理矿工)

The POS Mining works depending on the POW mining, which is operated by a delegate miner.
To be a delegate miner, you must be a normal miner first. see the above section(POW Mining).

POS 挖矿依赖于POW挖矿，它通过代理矿工来进行操作。
为了成为代理矿工，你首先需要是一个普通矿工。 请查看上一节(POW 挖矿)。


To register a delegate miner, excute this command:

为了注册代理矿工，需要执行这个命令：

```
> eth.sendTransaction({from:eth.coinbase,txType:1,delegateFee:100000})
"0x...................." 
```

The transaction is successfully generated and sent if a tx hash is returned.

如果返回交易hash，说明交易已经成功生成并发送。

You can check whether the registration works by the following command:

你可以通过这个命令检查注册是否成功。

```
> eth.getAllDelegateMiners()
{ 
  0x089····21f4: { 
    DepositBalance: 1e+24, 
    FeeRatio: 200000 
  }, 
  0x9d9····20b4: { 
    DepositBalance: 0, 
    FeeRatio: 100000 
  }, 
  0xbd6····ad7d: { 
    DepositBalance: 1e+24, 
    FeeRatio: 300000 
  } 
}

```

The coinbase address would be shown in that list after the registration works.

注册成功后，你的coinbase地址将显示在这个列表中。

After that, whenever a block is mined by this delegate miner, the pos profits is paid to all its deposit users simultaneously.

此后，每当一个区块被你的代理矿工挖出，pos收益将在同时发放给所有抵押给你的用户。

More information about pulsar API can be found in http://www.bosha.com/expand.html

更多关于pulsar API 的信息请查阅 http://www.bosha.com/zh-CN/expand.html
