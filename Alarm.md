## 概要
* 目覚まし時計のようなアラームを鳴らすことができる
* Cronのように定期的にJobを回す仕組みがある
(但し、Android5系以降は、JobSchedulerというAPIが提供されてこちらを使うことが推奨される)
　使用用途としては、定期的にJobを回すことを想定しているが、省電力の関係(Doze,AppStandby)で、ドンピチャな時間指定定期実行(例えば、0時、1時、2時など)は難しい場面が出てくる。
ゆるい定期実行ができるというニュアンス。

* Dozeは、Android M (API 23)で登場し、Android N (API 24)で強化
* API 23時点でのDozeモードは、１種類のみだったが、API 24で浅いDozeと深いDozeに分かれた。

#### API 23 時点でのDozeモード(以下の条件が30分続くとDoze状態)
* バッテリー駆動
* スクリーンOFF
* 静止状態(Stationary)
※Dozeじゃなくなるのは、上記のいずれかの条件がなくなる or 定期的に訪れるメンテナンスウィンドウ

#### API 24 時点でのDozeモードは、以下の条件
* 浅いDoze(メンテナンスウィンドウへの突入間隔 1回目、5分後 以後5分増!?(10分、15分、20分・・・!?後ほど調査)
    * バッテリー駆動
    * スクリーンOFF
* 深いDoze((メンテナンスウィンドウへの突入間隔 1回目、1時間後で、以後倍々で2時間、4時間となっていくが、6時間間隔が上限らしい)
    * API 23 時点のDozeと同じ    
    ※深いDoze条件下でも、いきなりいかない。浅いDozeになってから深いDozeモードになっていく。

### Doze中の制限
#### 浅いDozeの場合    
* ネットワークアクセスの停止    
* SyncAdapter、Job Scheduler の停止      
※重要 浅いDoze中は AlarmManager が利用可能であるが、ネットワークは利用できない
(ネットワークが利用できない)    
但し、setAlarmClockは大丈夫。

#### 深いDozeの場合 
* 浅いDozeの制限すべて
* Wake Lockの取得を無視
* AlarmManagerを無視
* GPSとWi-Fiのスキャンを停止
* 深いDozeにあってはAlarmManagerも利用できなくなる

DozeはAndroid M (API 23)で初めて登場し、Android N (API 24)で強化された。

## 詳細
**4系〜set, repeating**   
* 数秒遅れることがある(12:00ジャストなどは厳しい)    

**4系〜setExact**   
* ほぼほぼに受け取れます。1秒以内のずれはある！？
(12:00-12:01)  

**5系〜set, setExact, repeating(使えないかも。後で調べる)**    

**6,7系〜setAlarmClock**   
   * バッテリーは消費するが、Doze下でも発火する    
   * 分秒に厳しい仕様の場合は、こちらしかないかな。  

**6,7系〜setAndAllowWhileIdle(時間が正確ではない)(setのDoze対応版)**   
* 9分に1回の制限   
* 10秒間の実行制限  

**6,7系〜setExactAndAllowWhileIdle(setExactのDoze対応版)**    
* 9分に1回の制限   
* 10秒間の実行制限   
※set, setExactは、ver6以上ではもう使う場面ない!?

**Android 7.0 から Direct Bootは要注意**    
->後ほど追記



### まとめ
今のところ、目覚ましなどのアプリのような秒単位で正確にタスクを実行するには、setAlarmClockしかない。
