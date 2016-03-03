
## Example 1 - basic usage

```js
var clock = new Clock([tick], { start: true });

function tick(timeStamp, deltaTime) {
    console.log({ timeStamp:timeStamp, deltaTime:deltaTime });
}
```

setInterval(tick, 1000 / 60) を行います。  
コールバックの間隔はCPUと負荷に依存します。  
アニメーション用途に使うことも可能ですがお勧めはしません。  
この例では 17〜18ms 間隔で動作しています。

```
Object { timeStamp:  17, deltaTime: 17 }
Object { timeStamp:  35, deltaTime: 18 }
Object { timeStamp:  52, deltaTime: 17 }
Object { timeStamp:  70, deltaTime: 18 }
Object { timeStamp:  87, deltaTime: 17 }
Object { timeStamp: 104, deltaTime: 17 }
Object { timeStamp: 122, deltaTime: 18 }
Object { timeStamp: 139, deltaTime: 17 }
Object { timeStamp: 156, deltaTime: 17 }
Object { timeStamp: 242, deltaTime: 17 }
```

## Example 2 - debugging

```js
var clock = new Clock([tick], { wait: 100, start: true });

function tick(timeStamp, deltaTime) {
    console.log({ timeStamp:timeStamp, deltaTime:deltaTime });
}
```

setInterval(tick, 100) を行います。  
コールバックの間隔はCPUと負荷に依存します  
デバッグ用途に利用できます。  
この例では 101 〜 102ms 間隔で動作しています。

```
Object { timeStamp:  101, deltaTime: 101 }
Object { timeStamp:  203, deltaTime: 102 }
Object { timeStamp:  304, deltaTime: 101 }
Object { timeStamp:  406, deltaTime: 102 }
Object { timeStamp:  507, deltaTime: 101 }
Object { timeStamp:  608, deltaTime: 101 }
Object { timeStamp:  709, deltaTime: 101 }
Object { timeStamp:  811, deltaTime: 102 }
Object { timeStamp:  913, deltaTime: 102 }
Object { timeStamp: 1015, deltaTime: 102 }
```

## Example 3 - use pulse

```js
var clock = new Clock([tick], { wait: 100, pulse: 100, start: true });

function tick(timeStamp, deltaTime) {
    console.log({ timeStamp:timeStamp, deltaTime:deltaTime });
}
```

setInterval(tick, 1000 / 60) を行います。  
コールバックの間隔はCPUと負荷に依存します。  
ゆっくりと tick が呼ばれます。  
tickに通知される timeStamp と deltaTime の値は  
ペースメイクされた理想的なクロックが供給されます。  
レンダリングのデバッグ用途に使用できます。  

```
Object { timeStamp:  101, deltaTime: 100 }
Object { timeStamp:  201, deltaTime: 100 }
Object { timeStamp:  301, deltaTime: 100 }
Object { timeStamp:  401, deltaTime: 100 }
Object { timeStamp:  501, deltaTime: 100 }
Object { timeStamp:  601, deltaTime: 100 }
Object { timeStamp:  701, deltaTime: 100 }
Object { timeStamp:  801, deltaTime: 100 }
Object { timeStamp:  901, deltaTime: 100 }
Object { timeStamp: 1001, deltaTime: 100 }
```

## Example 4 - use requestAnimationFrame

```js
var clock = new Clock([tick], { vsync: true, start: true });

function tick(timeStamp, deltaTime) {
    console.log({ timeStamp:timeStamp, deltaTime:deltaTime });
}
```

requestAnimationFrame(tick) を行います。  
コールバックの間隔はCPUと負荷に依存します。  
アニメーション用途に利用できます。  
この例では 16.1〜17.2ms 間隔で動作しています。

```
Object { timeStamp:   0,                 deltaTime:  0                 }
Object { timeStamp:  16.7420000070706,   deltaTime: 16.7420000070706   }
Object { timeStamp:  33.01600000122562,  deltaTime: 16.27399999415502  }
Object { timeStamp:  50.211000023409724, deltaTime: 17.195000022184104 }
Object { timeStamp:  66.37300000875257,  deltaTime: 16.161999985342845 }
Object { timeStamp:  83.53100001113489,  deltaTime: 17.158000002382323 }
Object { timeStamp:  99.89400001359172,  deltaTime: 16.36300000245683  }
Object { timeStamp: 116.54000001726672,  deltaTime: 16.646000003675    }
Object { timeStamp: 133.28400001046248,  deltaTime: 16.743999993195757 }
Object { timeStamp: 149.7240000171587,   deltaTime: 16.44000000669621  }
```

## Example 5 - use spike

```js
var clock = new Clock([tick], { vsync: false, start: true, wait: 100, pulse: 20, offset: 0, spike: spike });

function tick(timeStamp, deltaTime) {
    console.log({ timeStamp:timeStamp, deltaTime:deltaTime });
}
function spike(timeStamp, pulse, counter) {
    return (counter % 10 === 0) ? pulse * 2 : pulse;
}
```

setInterval(tick, 1000 / 60) を行います。  
コールバックの間隔はCPUと負荷に依存します。  
ゆっくりと tick が呼ばれます。  
tickに通知される timeStamp と deltaTime の値は  
ペースメイクされた理想的なクロックが供給されます。  
レンダリングのデバッグ用途に使用できます。  
spike 関数は10回に1回不整脈を発生させ、pulse を 2倍にします。

```
Object {timeStamp: 101, deltaTime: 40}  // spike()
Object {timeStamp: 121, deltaTime: 20}
Object {timeStamp: 141, deltaTime: 20}
Object {timeStamp: 161, deltaTime: 20}
Object {timeStamp: 181, deltaTime: 20}
Object {timeStamp: 201, deltaTime: 20}
Object {timeStamp: 221, deltaTime: 20}
Object {timeStamp: 241, deltaTime: 20}
Object {timeStamp: 261, deltaTime: 20}
Object {timeStamp: 281, deltaTime: 20}
Object {timeStamp: 321, deltaTime: 40}  // spike()
Object {timeStamp: 341, deltaTime: 20}
Object {timeStamp: 361, deltaTime: 20}
Object {timeStamp: 381, deltaTime: 20}
Object {timeStamp: 401, deltaTime: 20}
Object {timeStamp: 421, deltaTime: 20}
Object {timeStamp: 441, deltaTime: 20}
Object {timeStamp: 461, deltaTime: 20}
Object {timeStamp: 481, deltaTime: 20}
Object {timeStamp: 501, deltaTime: 20}
Object {timeStamp: 541, deltaTime: 40}  // spike()
Object {timeStamp: 561, deltaTime: 20}
```