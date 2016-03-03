## Namespace

Clock オブジェクトは、WebModule 名前空間以下に配置(`WebModule.Clock`)されています。  

Clock.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
Clock オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

Clock オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.Clock.xxx` と記述してください。



- [new Clock](#clock) - インスタンスを生成します
    - [get Clock#active](#clockprototypeactive) - クロックを供給中ならtrueになります
    - [Clock#start](#clockprototypestart) - クロックの供給を開始します
    - [Clock#stop](#clockprototypestop) - クロックの供給を停止します
- register / unregister tick functions
    - [Clock#on](#clockprototypeon) - 定期的に呼び出すコールバック関数を登録します
    - [Clock#off](#clockprototypeoff) - 定期的に呼び出すコールバック関数の登録を抹消します
    - [Clock#has](#clockprototypehas) - コールバック関数が登録済みならtrueを返します
    - [Clock#clear](#clockprototypeclear) - 登録済みのコールバック関数を全て抹消します
- utility
    - [Clock#now](#clocknow) - インスタンス生成時刻を基準とした現在時刻を返します

## Clock

new Clock(ticks:TickFunctionArray = [], options:Object = {}) はインスタンスを作成し返します。

ticks にはコールバックする関数(tick)の配列を指定します。tick は一定間隔で呼び出される関数の総称です(onEnterFrame と呼ばれる事もあります)。

インスタンスの生成直後はクロックの供給が行われていません。
クロックの供給は [Clock#start()](#clockprototypestart) で開始するか、options に `{ start: true }` を指定します。

options には以下のプロパティを指定できます。

| options               | description    |
|-----------------------|----------------|
| vsync:Boolean = false | requestAnimationFrame(tick) を使用します |
| wait:Number = 1000 / 60  | setInterval(tick, wait) を使用します |
| pulse:Number = 0.0    | timeStamp と deltaTime の値を pulse の値で整形します |
| spike:Function = null | 不整脈を起こす関数を指定します |
| start:Boolean = false | Clock#start() を行います |

- vsync が false なら、クロックの供給源に setInterval(tick, wait) を使用します
- vsync が true なら、クロックの供給源に requestAnimationFrame(tick) を使用します
    - requestAnimationFrame が利用できない環境では setTimeout(tick, 1000 / 60) で代用します
- pulse を指定しない場合は、tick に渡される引数(timeStamp, deltaTime)が環境に依存した値になります
- pulse を指定した場合は、timeStamp, deltaTime が pulse の数値で整形され正弦波のような正確な値になります
- spike には不整脈を起こす関数を指定します
    - pulse は整ったクロックを供給する機能で、spike はその反対の不整脈を生成する機能です
    - spike は pulse に 0 以外の値を指定した場合にのみ有効になります
    - spike は `spike(timeStamp:Number, pulse:Number, counter:Integer):Number` の形でコールバックします
        - timeStamp には現在のタイムスタンプが格納されています
        - pulse には options.pulse の値が格納されています
        - counter はゼロから始まるカウンター値です。Clock.js の内部関数(_enterFrame)が setInterval や requestAnimationFrame からコールバックされる度に +1 します
        - spike 関数は pulse の値を返す必要があります。Clock.js は spike の戻り値を元に timeStamp と deltaTime を調整します


```js
var clock = new Clock([tick], { vsync: true, start: true });

function tick(timeStamp, deltaTime) {
    console.log(timeStamp, deltaTime);
}
```

こちらの[使用例](./Examples)も参照してください。


## Clock.prototype.start

Clock#start():this は、クロックの供給を開始します。

クロック供給中は、登録済みのコールバック関数(tick)が順次呼び出されます。

## Clock.prototype.stop

Clock#stop():this は、クロックの供給を停止します。

クロックの供給を停止すると、コールバック関数(tick)は呼ばれなくなります。

## Clock.prototype.active

Clock#active:Boolean は、クロックを供給中なら true になります。

## Clock.prototype.on

Clock#on(tick:Function):this はコールバック関数(tick)を登録します。  
既にtickが登録されている場合は無視します(二重登録できません)。

tick は tick(timeStamp:Number, deltaTime:Number):void の形でコールバックします。

- timeStamp は new Clock() でインスタンスを作成した時点からの経過秒数(単位はms)です
- deltaTime は `今回のtimeStamp - 前回のtimeStamp` の値(差分,単位はms)です
- `new Clock(, { pulse: ... })` を指定した場合は、timeStamp と deltaTime は pulse の値で整形されます
    - pulse が100なら timeStamp は 100以上の値になります。
    - pulse が100なら deltaTimeは常に100になります

## Clock.prototype.off

Clock#off(tick:Function):this は [Clock#on](#clockprototypeon) で登録済みのコールバック関数を抹消します。

## Clock.prototype.has

Clock#has(tick:Function):Boolean は tick が登録済みなら true を返します。

## Clock.prototype.clear

Clock#clear():this は [Clock#on](#clockprototypeon) で登録済みのコールバック関数を全て抹消します。

## Clock.prototype.now

Clock#now():Number は インスタンスが生成された時刻( new Clock() を行った時刻) を基準点(ゼロ)とした現在時刻を返します。

```js
var clock = new Clock();

clock.now(); // 1234

```