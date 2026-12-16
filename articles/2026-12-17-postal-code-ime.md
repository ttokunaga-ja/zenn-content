---
title: "ワンタイムパスワードに学ぶ、数字だけを入力するフォームのUX設計と実装"
emoji: "⌨️"
type: "tech"
topics: ["javascript", "html", "ime", "ux"]
published: false
---

郵便番号を7桁打ち終えたところで「半角数字で入力してください」と弾かれ、わざわざ全角の数字を半角に直したことはありませんか？

Macでワンタイムパスワードを入力したときは、日本語入力のままでも変換候補が出ず、数字キーを押すだけで半角数字が入りました。

この体験をPCの郵便番号欄でも再現するために、 `readonly` と `keydown` を組み合わせました。

[atenaMakerのCSV作成ページ](https://atena.takumi-tokunaga.com/csv)の郵便番号欄で、日本語入力のまま `1000001` と打ってみてください。

## 最小実装

`readonly` でブラウザによる文字の挿入を止め、数字キーを押したときに `setRangeText()` で選択範囲を置き換えます。

```html
<label>郵便番号 <input id="zip" readonly></label>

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
      const digit = /^(?:Digit|Numpad)([0-9])$/.exec(e.code);
      if (!digit || zip.value.length - (end - start) >= 7) return;
      if (e.code.startsWith("Numpad") && e.key.length > 1 && e.key !== "Process") return;
      text = digit[1];
    }

    e.preventDefault();
    zip.setRangeText(text, start, end, "end");
  });
</script>
```

IMEを通すと `e.key` が `"Process"` になることがあるため、数字の判定には物理キーを示す `e.code` を使いました。

:::message
最初は通常の入力欄で `keydown` 時に数字を挿入していました。すると、IMEの確定分も加わり、`1` を1回押しただけで `11` になることがありました。これが `readonly` を使った理由です。
:::

## 実際のフォームでの注意点

`readonly` はスクリーンリーダーに読み取り専用と伝わり、ブラウザによっては貼り付けもできません。atenaMakerではキーボードアイコンから通常入力に戻せるようにしました。タッチ端末では最初から `inputmode="numeric"` を指定した通常の入力欄を使っています。

実際のコードは[atenaMakerのGitHubリポジトリ](https://github.com/ttokunaga-ja/atenaMaker)で確認できます。
