---
title: "Macで日本語入力のまま郵便番号を打ちたくて、readonlyを使ってみた"
emoji: "⌨️"
type: "tech"
topics: ["javascript", "html", "ime", "macos"]
published: false
---

Macで氏名を入力して、次に郵便番号を打つ。数字を7桁入れるだけなのに、変換候補が出て、Enterで確定する。番地や建物名を入力するときには、また日本語を使います。

宛名ラベルを作る **atenaMaker** で、この入力モードの切り替えを省きたくて、PCの郵便番号欄だけに `readonly` を使ってみました。

## 「1」を押すと「11」になった

最初は `inputmode="numeric"` を指定し、全角数字を確定後に半角に変換していました。保存する値は整いますが、私のMacでは入力中にIMEの候補が出ます。

そこで、`keydown` で数字キーを拾って半角の `1` を挿入してみました。すると、IMEが確定した `１` も後から入り、半角に変換すると `11` になりました。

同じ数字を続けて入力する郵便番号もあるので、重複した数字を消すわけにはいきません。そこで、**ブラウザによる文字の挿入を `readonly` で止め、数字の挿入をJavaScriptに一本化**しました。

## 最小実装

以下をHTMLファイルとして保存すると、数字の入力、選択範囲の置き換え、Backspaceを試せます。

```html
<label>郵便番号 <input id="zip" type="text" readonly inputmode="none"></label>

<script>
  const zip = document.querySelector("#zip");

  zip.addEventListener("keydown", (e) => {
    if (e.isComposing || e.ctrlKey || e.metaKey || e.altKey || e.shiftKey) return;

    let start = zip.selectionStart;
    const end = zip.selectionEnd;
    let text = "";

    if (e.key === "Backspace") {
      if (start === end) start = Math.max(0, start - 1);
    } else {
      // IME経由でkeyがProcessになる場合も、物理キーの位置から数字を拾う
      const match = e.code.match(/^(?:Digit|Numpad)([0-9])$/);
      if (e.code.startsWith("Numpad") && e.key.length > 1 && e.key !== "Process") return;
      if (!match || zip.value.length - (end - start) >= 7) return;
      text = match[1];
    }

    e.preventDefault();
    zip.setRangeText(text, start, end, "end");
  });
</script>
```

`readonly` でもフォーカスや範囲選択はできます。`setRangeText` の最後に `"end"` を指定すると、挿入した数字の直後にカーソルが移ります。7桁入力済みでも、1桁だけ選択して打ち直せます。

## 実際に試す

[atenaMakerのCSV作成ページ](https://atena.takumi-tokunaga.com/csv)で、Macの入力モードを日本語にしたまま、郵便番号欄に `1000001` と打ってみてください。入力途中に表示されるのは、端末内の住所辞書から検索した最大5件の候補です。

実際のアプリでは貼り付けやUndo・Redoも実装しました。ただし、読み取り専用欄では貼り付けができないブラウザもあり、スクリーンリーダーには読み取り専用と伝わります。そこで、欄内のキーボードアイコンから通常入力に戻せるようにしました。

タッチ端末では画面上の数字キーボードを使いたいので、最初から通常の入力欄にしています。
