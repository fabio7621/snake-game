# SNAKE EX JavaScript 原理教學

這個專案是一個單檔網頁遊戲，主要技術是原生 JavaScript、HTML Canvas、CSS 和瀏覽器事件。沒有使用遊戲引擎，也沒有使用額外 JavaScript 套件；外部資源只有 Google Fonts 的像素字體。

## 整體架構

`index.html` 分成三大部分：

- HTML：放畫面元素，例如分數欄、canvas、開始畫面、暫停畫面、按鈕。
- CSS：處理復古像素風、排版、按鈕、發光、響應式尺寸。
- JavaScript：負責遊戲狀態、移動邏輯、碰撞判斷、道具效果、繪圖與輸入。

## 棋盤與座標

遊戲棋盤是 `20 x 20` 格：

```js
const COLS = 20, ROWS = 20;
```

程式中的蛇、食物、障礙物都使用格子座標，例如：

```js
{ x: 10, y: 10 }
```

真正畫到 canvas 時，才會乘上 `CELL` 轉成像素座標：

```js
ctx.fillRect(seg.x * CELL, seg.y * CELL, CELL, CELL);
```

這樣做的好處是遊戲邏輯很乾淨：移動一格就是 `x + 1`、`y - 1`，不用直接操作複雜的像素位置。

## 遊戲狀態

主要狀態包含：

```js
let snake, dir, nextDir, foods, obstacles;
let score, best, level;
let gameState = 'idle';
let gameMode = 'classic';
let powerups = {};
```

其中：

- `snake`：陣列，第一個元素是蛇頭，後面是身體。
- `dir`：目前移動方向。
- `nextDir`：玩家下一次想轉的方向。
- `foods`：目前場上的食物。
- `obstacles`：障礙物。
- `gameState`：目前是在開始前、遊玩中、暫停或結束。
- `gameMode`：經典、障礙物或傳送門模式。
- `powerups`：目前正在生效的道具。

## 初始化遊戲

`init()` 會把遊戲恢復到一局新的狀態：

- 把蛇放在棋盤中央。
- 設定初始方向往右。
- 分數歸零、等級設為 1。
- 清空食物、障礙物、道具。
- 如果是 `WALL` 模式就產生障礙物。
- 產生兩個食物。

蛇的資料結構像這樣：

```js
snake = [
  { x: mid,     y: mid },
  { x: mid - 1, y: mid },
  { x: mid - 2, y: mid },
];
```

這代表蛇頭在中間，身體往左延伸。

## 遊戲迴圈

遊戲的核心是 `tick()`：

```js
function tick() {
  if (gameState !== 'playing') return;
  // 更新方向
  // 計算新蛇頭
  // 判斷碰撞
  // 判斷有沒有吃到食物
  // 更新道具時間
  // 更新 UI
  // 重新繪圖
  // 安排下一次 tick
}
```

專案使用 `setTimeout` 安排下一回合：

```js
loopTimer = setTimeout(tick, getSpeed());
```

它沒有使用固定的 `setInterval`，原因是速度會因為等級與慢速道具改變。每一回合重新呼叫 `getSpeed()`，就能讓下一回合立刻使用新的速度。

## 蛇如何移動

蛇的移動靠陣列操作：

```js
snake.unshift({ x: hx, y: hy });
snake.pop();
```

意思是：

1. 把新蛇頭加入陣列最前面。
2. 如果沒有吃到食物，就移除最後一節尾巴。

這樣蛇的長度不變，看起來就像往前移動一格。

如果吃到食物，就不移除尾巴，蛇會變長。

## 方向控制

鍵盤、D-pad、滑動螢幕最後都會呼叫同一個函式：

```js
setDir(d)
```

`setDir()` 會禁止 180 度反轉：

```js
if (d.x !== 0 && d.x === -dir.x) return;
if (d.y !== 0 && d.y === -dir.y) return;
```

例如蛇正在往右，就不能立刻往左，因為那會直接撞到自己的身體。

## 碰撞判斷

碰撞主要用 `some()` 檢查是否有物件跟蛇頭在同一格：

```js
obstacles.some(o => o.x === hx && o.y === hy)
snake.some(s => s.x === hx && s.y === hy)
```

撞牆則看新蛇頭是否超出棋盤：

```js
hx < 0 || hx >= COLS || hy < 0 || hy >= ROWS
```

如果是 `PORTAL` 模式，超出邊界不會死，而是用取餘數包回另一側：

```js
hx = (hx + COLS) % COLS;
hy = (hy + ROWS) % ROWS;
```

## 食物產生與權重

食物種類放在 `FOOD_TYPES`：

```js
normal: { pts: 10, weight: 60 }
golden: { pts: 30, weight: 12, effect: 'double' }
```

`weight` 是出現機率的權重。權重越高越常出現。

`pickFoodType()` 使用「加權隨機」：

1. 把所有權重加總。
2. 產生一個 0 到總權重之間的隨機數。
3. 依序扣掉每個食物的權重。
4. 扣到小於等於 0 的那個食物就是結果。

這是遊戲中很常見的掉落表邏輯。

## 道具系統

道具存在 `powerups` 物件中：

```js
powerups.double = {
  endsAt: now + 6000,
  duration: 6000
};
```

`endsAt` 是道具結束時間。每次 `tick()` 都會檢查：

```js
if (now >= powerups[type].endsAt) {
  delete powerups[type];
}
```

這種寫法比「每回合扣 1」更準，因為遊戲速度可能會變快或變慢。

## Canvas 繪圖

`draw()` 每次都會把畫面完整重畫：

1. 畫背景格點。
2. 畫傳送門邊框。
3. 畫障礙物。
4. 畫食物。
5. 畫蛇身。
6. 畫蛇頭眼睛。

Canvas 是「立即模式」繪圖，它不會自動記住有哪些物件，所以每一幀都要重新畫一次。

背景格點使用 offscreen canvas：

```js
gridCanvas = document.createElement('canvas');
```

因為背景不常變，先畫到看不見的 canvas，再用 `drawImage()` 貼上，可以少做很多重複工作。

## 動畫效果

食物的發光大小使用 `Math.sin()` 做呼吸效果：

```js
const pulse = 0.8 + 0.2 * Math.sin(age * 3.5);
```

`sin` 會在 `-1` 到 `1` 之間來回變化，所以可以做出規律的放大縮小。

蛇身漸層使用線性插值 `lerp()`：

```js
function lerp(a, b, t) {
  return a + (b - a) * t;
}
```

越靠近蛇頭顏色越亮，越靠近尾巴顏色越暗。

## 使用到的瀏覽器概念

- DOM：用 `document.getElementById()` 取得畫面元素。
- Event Listener：監聽鍵盤、按鈕、觸控與視窗 resize。
- Canvas 2D API：用 `fillRect()`、`arc()`、`drawImage()` 繪圖。
- localStorage：保存最高分。
- setTimeout：控制遊戲迴圈。
- Date.now：計算道具剩餘時間。
- Array 方法：`some()`、`findIndex()`、`splice()`、`unshift()`、`pop()`。

## 可以練習改造的方向

- 新增更多食物，例如炸彈、加速、穿牆。
- 加入音效。
- 加入難度選擇。
- 把 JS 拆成獨立的 `game.js`。
- 把 CSS 拆成獨立的 `style.css`。
- 新增排行榜或關卡系統。

