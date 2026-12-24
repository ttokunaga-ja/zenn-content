---
title: "ゲームの迷路を自動生成する：区画分割と全域木で「必ず解ける」を保証する"
emoji: "🧩"
type: "tech"
topics: ["アルゴリズム", "typescript", "ゲーム開発", "迷路"]
published: true
---

迷路の自動生成というと、穴掘り法や棒倒し法が有名です。ただ、ゲームの地形として使うには、「迷路になっている」以外の条件も満たさなければなりません。

- どの迷路でも、開始地点からゴールまで**必ず歩ける**
- 行き止まりと回り道の量を**調整できる**
- 難しさが迷路ごとに**ばらつきすぎない**
- 同じ迷路を**何度でも再現できる**

この記事では、部屋と通路でできた迷路を作り、上の条件を満たす方法を解説します。

まず、この記事のコードが160×160マスの迷路を作る様子です。最初に**実時間**、続けて**15,000倍に遅くした**ものを繰り返します。

![迷路が作られる様子。実時間では一瞬で完成し、15,000倍スローでは区画、部屋、通路、ゴールの順にできていく](/images/2026-12-22-game-maze-generation/generation.gif)

実際にかかる時間は約0.88ミリ秒で、画面が1回書き換わる時間（60Hzで約16.7ミリ秒）より短いため、実時間では途中の様子が見えません。

:::details 時間の測り方
Apple M4 Pro、Node.js 26で、起動直後の1回目の生成を41回測った中央値です。画面への描画は含みません。スロー再生では、段階ごとの実測時間を15,000倍に延ばし、各段階の中は等間隔で進めています。同じ処理を繰り返すと実行環境の最適化が効き、約0.02ミリ秒まで縮みます。
:::

流れを段階ごとに並べると、次のようになります。

![区画に分け、部屋を置き、つなぎ、掘るまでの4段階](/images/2026-12-22-game-maze-generation/steps.png)

コードはTypeScriptで、外部ライブラリは使いません。上から順につなげると、そのまま動きます。

## 手法を選ぶ

代表的な手法には、できる迷路に次の傾向があります。

| 手法 | できる迷路の傾向 |
| --- | --- |
| 深さ優先探索（穴掘り法） | 分岐が少なく、長い一本道が多い |
| クラスカル法・プリム法 | 短い行き止まりが多い |
| ウィルソン法 | 偏りがなく、あらゆる迷路が同じ確率で出る |
| 区画分割（BSP） | 部屋と通路に分かれ、部屋が全体に散らばる |

上の3つは、どの2点を結ぶ道も1本だけの迷路（完全迷路）を作ります。一度間違えると来た道を戻るしかないため、歩き回るゲームでは単調になりがちです。[^nystrom]

そこで、**部屋の配置は区画分割、つなぎ方はクラスカル法**と役割を分けます。マス目ではなく部屋を単位にすると、つなぎ方を考える対象が数万マスから数十部屋に減り、後の調整も簡単になります。

[^nystrom]: Bob Nystromも、ダンジョン生成の解説[Rooms and Mazes](https://journal.stuffwithstuff.com/2014/12/21/rooms-and-mazes/)で、完全迷路は行き止まりで引き返すことが多く、遊ぶには面白さに欠けると述べています。手法ごとの傾向は[Maze generation algorithm（Wikipedia）](https://en.wikipedia.org/wiki/Maze_generation_algorithm)を参考にしました。

## 準備：再現できる乱数

`Math.random()` にはシード値を渡せないので、同じ迷路をもう一度作れません。シード値を受け取る小さな乱数（mulberry32）を用意します。

```ts
function createRandom(seed: number) {
  let state = seed >>> 0;
  return () => {
    state = (state + 0x6d2b79f5) | 0;
    let t = Math.imul(state ^ (state >>> 15), state | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

迷路をシード値だけで表せるので、「同じ迷路で再挑戦」や不具合の再現には、数値を1つ保存すれば足ります。

:::message
乱数を呼ぶ順番や回数を変えると、同じシード値でも別の迷路になります。敵やアイテムの配置を後から足すなら、迷路の形を決め終えた後に乱数を使うと、形に影響しません。
:::

共通で使う定数と型は次のとおりです。

```ts
const SIZE = 160; // 迷路の一辺（マス）
const MIN = 20; // 区画の一辺の最小値
const WIDTH = 3; // 通路の幅（奇数）

type Rect = { x: number; y: number; w: number; h: number };
type Point = { x: number; y: number };
type Edge = { a: number; b: number; door: Point };
type Random = () => number;

// min 以上 max 以下の整数
const integer = (random: Random, min: number, max: number) =>
  min + Math.floor(random() * (max - min + 1));
const center = (r: Rect): Point => ({
  x: r.x + Math.floor(r.w / 2),
  y: r.y + Math.floor(r.h / 2),
});
```

## 1. 区画に分ける

全体を1つの長方形とみなし、長い辺を2つに切ることを繰り返します。切ると最小値 `MIN` を下回る大きさになったら止めます。

```ts
function split(rect: Rect, random: Random): Rect[] {
  const vertical = rect.w >= rect.h; // 長い辺を切る
  const side = vertical ? rect.w : rect.h;
  if (side < MIN * 2) return [rect];

  const cut = integer(
    random,
    Math.max(MIN, Math.ceil(side * 0.4)),
    Math.min(side - MIN, Math.floor(side * 0.6)),
  );
  const [first, second] = vertical
    ? [{ ...rect, w: cut }, { ...rect, x: rect.x + cut, w: rect.w - cut }]
    : [{ ...rect, h: cut }, { ...rect, y: rect.y + cut, h: rect.h - cut }];
  return [...split(first, random), ...split(second, random)];
}
```

切る位置の範囲が、迷路の個性を決めます。上のコードの40〜60%では、部屋の数が27〜45とばらつきました。範囲を狭めるほど区画の大きさがそろい、部屋の数も安定します。

## 2. 部屋を置く

各区画の中に、部屋を1つずつ置きます。区画の端から3マス以上空けるので、部屋どうしが重なる心配はありません。重なりの判定も、置き直しも不要です。

```ts
function placeRoom(section: Rect, random: Random): Rect {
  const w = integer(random, 9, section.w - 6);
  const h = integer(random, 9, section.h - 6);
  return {
    x: section.x + integer(random, 3, section.w - w - 3),
    y: section.y + integer(random, 3, section.h - h - 3),
    w,
    h,
  };
}
```

## 3. つなぐ

### 隣り合う区画を探す

通路の候補は、辺を共有する区画の組です。共有する辺の真ん中を、通路が通る点 `door` にします。

```ts
function findEdges(sections: Rect[]): Edge[] {
  const edges: Edge[] = [];
  for (let a = 0; a < sections.length; a++)
    for (let b = 0; b < sections.length; b++) {
      const p = sections[a];
      const q = sections[b];
      // a の右の辺が b の左の辺に接する
      const top = Math.max(p.y, q.y);
      const bottom = Math.min(p.y + p.h, q.y + q.h);
      if (p.x + p.w === q.x && bottom - top >= WIDTH)
        edges.push({ a, b, door: { x: q.x, y: Math.floor((top + bottom) / 2) } });
      // a の下の辺が b の上の辺に接する
      const left = Math.max(p.x, q.x);
      const right = Math.min(p.x + p.w, q.x + q.w);
      if (p.y + p.h === q.y && right - left >= WIDTH)
        edges.push({ a, b, door: { x: Math.floor((left + right) / 2), y: q.y } });
    }
  return edges;
}
```

共有する辺が通路の幅より短い組は、候補から外しています。それでも、**全部屋がつながることは保証されます**。

1. 1つの長方形を切ると、切り口の両側に区画が並びます。
2. 切り口の端には、両側の区画が1つずつ、角をそろえて接しています。
3. どちらの辺も `MIN` 以上なので、この2つは必ず `MIN` 以上の長さを共有します。
4. `WIDTH` が `MIN` 以下なら、この組は必ず候補に残ります。

どの切り口でも両側をつなぐ候補が1つ以上あるので、切る前の状態へ順に戻していけば、全体がつながっているとわかります。

### 全域木を作り、輪を足す

候補をすべて掘ると、行き止まりのない網の目になってしまいます。そこで候補を無作為に並べ替え、**まだつながっていない部屋どうしのときだけ**採用します。クラスカル法で全域木を作る処理です。つながっているかどうかは、Union-Findで調べます。

```ts
function connect(count: number, edges: Edge[], loopRate: number, random: Random): Edge[] {
  const shuffled = [...edges];
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = integer(random, 0, i);
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }

  const parent = Array.from({ length: count }, (_, i) => i);
  const root = (i: number): number => (parent[i] === i ? i : (parent[i] = root(parent[i])));

  const tree: Edge[] = []; // 全部屋をつなぐ通路
  const rest: Edge[] = []; // つなぐと輪ができる通路
  for (const edge of shuffled) {
    const a = root(edge.a);
    const b = root(edge.b);
    if (a === b) rest.push(edge);
    else {
      parent[a] = b;
      tree.push(edge);
    }
  }
  return [...tree, ...rest.slice(0, Math.round(tree.length * loopRate))];
}
```

`tree` だけで全部屋がつながり、どの部屋へも道は1本です。`rest` は、足すと輪（回り道）ができる候補です。ここから一部を戻す割合 `loopRate` が、迷い方を調整するつまみになります。

![loopRateを変えた4つの迷路。赤い点は行き止まりの部屋](/images/2026-12-22-game-maze-generation/loops.png)

1000個の迷路で、通路が1本しかつながっていない部屋の割合を数えました。

| `loopRate` | 行き止まりの部屋 | 最も遠い部屋までの歩数（中央値） |
| ---: | ---: | ---: |
| 0 | 35.1% | 372 |
| 0.1 | 29.2% | 339 |
| 0.2 | 24.2% | 300 |
| 0.5 | 11.5% | 234 |
| 1 | 1.1% | 213 |

輪を足すほど行き止まりが減り、近道も増えます。`loopRate` は全域木の通路の本数に対する割合なので、迷路の大きさを変えても同じ感覚で使えます。

## 4. 通路を掘る

部屋の中心から `door` まで、L字に掘ります。両側の部屋から同じ `door` へ向かって掘るので、必ずつながります。

```ts
function carve(rooms: Rect[], edges: Edge[]) {
  const floor = new Uint8Array(SIZE * SIZE); // 0: 壁、1: 床
  const dig = (x0: number, y0: number, x1: number, y1: number) => {
    for (let y = Math.max(1, y0); y <= Math.min(SIZE - 2, y1); y++)
      for (let x = Math.max(1, x0); x <= Math.min(SIZE - 2, x1); x++) floor[y * SIZE + x] = 1;
  };
  const half = (WIDTH - 1) / 2;
  const line = (p: Point, q: Point) =>
    dig(
      Math.min(p.x, q.x) - half,
      Math.min(p.y, q.y) - half,
      Math.max(p.x, q.x) + half,
      Math.max(p.y, q.y) + half,
    );

  for (const r of rooms) dig(r.x, r.y, r.x + r.w - 1, r.y + r.h - 1);
  for (const { a, b, door } of edges)
    for (const room of [rooms[a], rooms[b]]) {
      const from = center(room);
      const corner = { x: door.x, y: from.y };
      line(from, corner);
      line(corner, door);
    }
  return floor;
}
```

L字の角は、部屋の中心と同じ高さ（`y`）で `door` の真上か真下に来ます。部屋の中心も `door` も同じ長方形の中か辺の上にあるので、L字の道がその区画を大きくはみ出すことはありません。離れた部屋を直接結ぶときに起きる「途中で別の部屋を突き抜ける」問題を避けられます。

ただし、境界に沿った通路どうしは重なることがあります。設計にない近道が増えますが、道がふさがることはありません。

## 5. ゴールまでの道のりをそろえる

ゴールを「開始地点から最も遠い部屋」にすると、迷路ごとに難しさが大きく変わります。**目標の道のりを決めて、それに最も近い部屋**を選びます。

まず、部屋を頂点、通路の長さを重みとして、ダイクストラ法で全部屋への道のりを求めます。

```ts
function distancesFrom(start: number, rooms: Rect[], edges: Edge[]) {
  const graph = rooms.map(() => [] as { to: number; length: number }[]);
  for (const { a, b, door } of edges) {
    const length = [a, b].reduce((sum, i) => {
      const c = center(rooms[i]);
      return sum + Math.abs(c.x - door.x) + Math.abs(c.y - door.y);
    }, 0);
    graph[a].push({ to: b, length });
    graph[b].push({ to: a, length });
  }

  const distance = rooms.map(() => Infinity);
  const waiting = new Set(rooms.keys());
  distance[start] = 0;
  while (waiting.size) {
    const next = [...waiting].reduce((p, q) => (distance[q] < distance[p] ? q : p));
    waiting.delete(next);
    for (const { to, length } of graph[next])
      distance[to] = Math.min(distance[to], distance[next] + length);
  }
  return distance;
}
```

数十部屋なら優先度付きキューは不要で、毎回すべて調べても十分に速く終わります。ゴールは、目標との差が最小の部屋です。

```ts
function chooseGoal(distance: number[], target: number) {
  const gap = (i: number) => Math.abs(distance[i] - target);
  return distance.map((_, i) => i).reduce((p, q) => (gap(q) < gap(p) ? q : p));
}
```

1000個の迷路で、2つの選び方を比べました。横軸は、ゴールまで実際に歩いた最短歩数です。

![目標に近い部屋を選ぶと160〜220歩に集まり、最も遠い部屋を選ぶと広く散らばる](/images/2026-12-22-game-maze-generation/goal.png)

| ゴールの選び方 | 最小 | 中央値 | 最大 |
| --- | ---: | ---: | ---: |
| 最も遠い部屋 | 130 | 300 | 548 |
| 目標（200）に最も近い部屋 | 101 | 187 | 219 |

実際の歩数が目標より少し短いのは、部屋の中では中心を通らずに角を切って進め、通路の重なりも近道になるためです。制限時間は、目標の値ではなく実測した歩数から決めるのが安全です。

最後に、すべてをつなげます。

```ts
function generateMaze(seed: number, loopRate = 0.2, target = 200) {
  const random = createRandom(seed);
  const sections = split({ x: 0, y: 0, w: SIZE, h: SIZE }, random);
  const rooms = sections.map((section) => placeRoom(section, random));
  const edges = connect(rooms.length, findEdges(sections), loopRate, random);
  const floor = carve(rooms, edges);
  const start = integer(random, 0, rooms.length - 1);
  const distance = distancesFrom(start, rooms, edges);
  return { sections, rooms, edges, floor, start, goal: chooseGoal(distance, target), distance };
}
```

## 6. 本当に歩けるかを確かめる

つながっていても、通路が体の幅より狭ければ通れません。生成とは別の方法で確かめるために、掘った後のマスを幅優先探索でたどります。**体の半径だけ壁を太らせる**と、大きさのある体を1つの点として扱えます。

```ts
function stepsFrom(floor: Uint8Array, from: Point, radius: number) {
  // 体の半径だけ壁を太らせ、中心が入れるマスだけを残す
  const open = (x: number, y: number) => {
    for (let dy = -radius; dy <= radius; dy++)
      for (let dx = -radius; dx <= radius; dx++)
        if (!floor[(y + dy) * SIZE + x + dx]) return false;
    return true;
  };
  const steps = new Int32Array(SIZE * SIZE).fill(-1);
  const queue = [from.y * SIZE + from.x];
  steps[queue[0]] = 0;
  for (const cell of queue)
    for (const next of [cell - 1, cell + 1, cell - SIZE, cell + SIZE]) {
      if (steps[next] >= 0 || !floor[next] || !open(next % SIZE, Math.floor(next / SIZE))) continue;
      steps[next] = steps[cell] + 1;
      queue.push(next);
    }
  return steps;
}
```

たくさんのシード値で、全部屋に着けることをテストします。

```ts
for (let seed = 0; seed < 1000; seed++) {
  const { rooms, floor, start } = generateMaze(seed);
  const steps = stepsFrom(floor, center(rooms[start]), 1);
  const reachable = rooms.every((room) => {
    const { x, y } = center(room);
    return steps[y * SIZE + x] >= 0;
  });
  if (!reachable) throw new Error(`シード値 ${seed} に着けない部屋がある`);
}
```

`loopRate` を5通りに変えて計5000個を調べ、すべての迷路で全部屋に着けました。生成の途中で「解けなければ作り直す」必要はなく、テストで確かめておくだけで済みます。

## 実用例：640×640マスに広げる

同じ考え方を、一人称視点で歩く640×640マスの迷路に使った例です。緑が開始地点、黄がゴールです。

![640×640マスの迷路を真上から見た図](/images/2026-12-22-game-maze-generation/large.png)

体の直径は3.5マスです。広げるにあたって、次の点を変えました。

| 項目 | 記事のコード | 実用例 | 理由 |
| --- | --- | --- | --- |
| 切る位置 | 40〜60% | 46〜54% | 部屋の数を安定させる（200個すべてで64部屋） |
| 通路の幅 | 3 | 25、境界だけ5 | 一人称視点で窮屈にせず、部屋の境目もわかるようにする |
| 目標の道のり | 200 | 960 | 歩く速さと制限時間に合わせる |
| ゴールの条件 | 道のりだけ | 直線距離200以上も加える | 壁のすぐ向こうがゴールになるのを防ぐ |

200個の迷路で測ると、ゴールまでの最短歩数は次のようになりました。

| ゴールの選び方 | 最小 | 中央値 | 最大 |
| --- | ---: | ---: | ---: |
| 最も遠い部屋 | 708 | 1316 | 2357 |
| 目標（960）に最も近い部屋 | 548 | 836 | 963 |

生成にかかる時間は中央値で0.66ミリ秒でした（Apple M4 Pro、Node.js 26）。つなぎ方と道のりを64部屋のグラフだけで計算し、約41万マスに触れるのは塗るときだけなので、広くしても負担になりません。

## まとめ

- **区画分割**で、重ならない部屋を全体に散らばらせる
- **全域木**で、全部屋がつながることを保証する
- **輪を足す割合**で、行き止まりと回り道の量を調整する
- **目標の道のり**に近い部屋をゴールにして、難しさをそろえる
- **体の幅を考えた探索**で、本当に歩けることを確かめる

調整の起点は `loopRate` と目標の道のりの2つです。まずこの2つを変えて、遊びの長さと迷い方を決めるのがおすすめです。

区画分割だけで部屋をつなぐ基本の方法は、[Basic BSP Dungeon generation（RogueBasin）](https://www.roguebasin.com/index.php/Basic_BSP_Dungeon_generation)に図付きの解説があります。
