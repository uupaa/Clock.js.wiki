Clock.js は、タイムラインアニメーションに適したクロックを供給するライブラリです。

# タイムラインアニメーションと解決すべき幾つかの課題

タイムラインアニメーションは、ゼロから始まる時間軸と軸上にマップされたイベントで構成されています。
これらのイベントを時間どおりにドライブするには、正確なクロックが必要になります。

```
0   200  400  600  800 1000 1200 1400 1600 1800 (ms)
+----+----+----+----+----+----+----+----+----+----->
       ^    ^    ^
       1    2    3

(1) スプライトA を表示
(2) スプライトB を表示
(3) スプライトA を移動
```

# よくあるアニメーション再生コードが抱える課題

以下は、ありがちなアニメーション再生コードです。  

```js
var lastTimeStamp = Date.now();

function tick() {
    setTimeout(tick, 1000 / 60);

    var timeStamp = Date.now();
    var deltaTime = timeStamp - lastTimeStamp; // 前回の呼び出しからの経過時間

    render(timeStamp, deltaTime);
}
setTimeout(tick, 1000 / 60);
```

このコードは幾つかの課題を抱えています。

## 課題1. setTimout による無駄な負荷

`setTimeout(tick, 1000 / 60)` は16.666ms毎にコールバックが発生し、1秒間に60回画面を更新できそうに見えますが、実際の動作はかなり異なります。  
実際に試した事がある方は、このようなコードでは安定して60fpsを出せない事をご存知でしょう。

簡単に改善しようと `setTimeout(tick, 1000 / 70)` としたとしても、こんどは一秒間に60回以上画面を更新しようとしてしまいます。

ブラウザは独自のリフレッシュレートとタイミングで画面を更新します。過剰な再描画命令は実際には画面に反映されず、ただただ無駄な負荷となります。  
滑らかなアニメーションを実現するには、ブラウザに余計な負荷をかけずに、リフレッシュレートに合わせて再描画を行う工夫が必要になります。

この課題を解決するには requestAnimationFrame と performance.now を使います。  
requestAnimationFrame はブラウザのリフレッシュタイミングでコールバックを発生させるため、無駄な描画負荷を無くす事ができます。

### requestAnimationFrame で改善したコード

```js
var lastTimeStamp = performance.now();

function tick(timeStamp) { // requestAnimationFrame は timeStamp を引数に渡す
    requestAnimationFrame(tick);

    var deltaTime = timeStamp - lastTimeStamp; // 前回の呼び出しからの経過時間

    render(timeStamp, deltaTime);
}
requestAnimationFrame(tick);
```

このコードでは Date.now() の省略も同時に行っており、さらなる負荷の軽減も同時に施しています。  
[requestAnimationFrame and Date.now in WebKit](http://uupaa.hatenablog.com/entry/2015/03/03/223344) も参照してください。

## 課題2. 不整脈とテスタビリティ

setTimeout の代わりに requestAnimationFrame を使ったコードにも、アニメーションの描画テストができないという課題が残っています。

描画テストは安定したクロックの供給を必要としますが、
requestAnimationFrame は負荷に応じてコールバックタイミングが異なるため、現在時刻(timeStamp)と経過時間(deltaTime)が安定せず、
そのままではアニメーションのテスト結果が毎回異なってしまいます。

この課題を解決するのが以下のコードです。  
timeStamp と deltaTime を 100ms 刻みの理想的な数値に整形しています。

```js
var pulse = 100; // 100ms 毎にパルスを発生させる
var lastTimeStamp = -1;

function tick() {
    requestAnimationFrame(tick);

    var timeStamp = 0; // 現在時刻(相対時間)
    var deltaTime = 0; // 前回の呼び出しからの経過時間

    if (lastTimeStamp < 0) {
        timeStamp = 0;
        deltaTime = pulse;
    } else {
        timeStamp = pulse + lastTimeStamp;
        deltaTime = pulse;
    }
    lastTimeStamp = timeStamp;

    render(timeStamp, deltaTime);
}
requestAnimationFrame(tick);
```

また、60fpsで再描画される画面を目視で確認することは中々できません。
ゆっくりとアニメーションさせつつ描画を確認できるようにするには以下のようなコードも必要でしょう。

```js
var speed = 1000; // コールバックの速度
var pulse = 100;  // 100ms 毎にパルスを発生させる
var lastTimeStamp = -1;

function tick() {
    var timeStamp = 0; // 現在時刻(相対時間)
    var deltaTime = 0; // 前回の呼び出しからの経過時間

    if (lastTimeStamp < 0) {
        timeStamp = 0;
        deltaTime = pulse;
    } else {
        timeStamp = pulse + lastTimeStamp;
        deltaTime = pulse;
    }
    lastTimeStamp = timeStamp;

    render(timeStamp, deltaTime);
}
setInterval(tick, speed);
```

## 課題3. visibility change event への対応

タブが inactive (background) になった場合はクロックの供給をストップし、アニメーションや音楽を停止するのが望ましい場合もあるでしょう。

visibility change event をハンドリングは以下のようにします。

```js
document.addEventListener("visibilitychange", handlePageVisibility);

function handlePageVisibility(event) {
    var hidden = document.hidden;

    callback(hidden);
}
```

上記のような理想的でシンプルなコードは visibility change event を実装している最新のブラウザでしか利用できません。

## 課題4. 複数のサブフレームワーク間の連携ミスによるフレーム遅延

動的なアニメーションを生成するシステムは、恐らく幾つかのサブシステムから構成されているはずです。

しかし、以下のようなバラバラのクロックで駆動する(連携がとれていない)サブシステムでは、
常時2〜3フレームものフレーム遅延が発生してしまっている可能性があります。

- ユーザの入力をモデルに反映させるサブシステムA
- setIntetval で駆動し、モデルの情報変更をレンダリングに反映される準備を行うサブシステムB
- サブシステムB から呼ばれ、setTimeout で動作し関連情報を収集するサブシステムC
- requestAnimationFrame で駆動するサブシステムC(レンダラー)

フレーム遅延を避けようとするならば、足並みを揃える、マスタークロックを供給する仕組みが必要でしょう。

## Clock の提供する機能

Clock.js が 課題1,2,4を解決するコードを提供し、[PageVisibilityEvent.js](https://github.com/uupaa/PageVisibilityEvent.js) が課題3を解決するコードを提供します。





