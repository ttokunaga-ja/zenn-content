---
title: "個人開発のAI利用構成と2026年11月の利用額をAPI換算する"
emoji: "💸"
type: "tech"
topics: ["ai", "openai", "codex", "claude", "個人開発"]
published: true
---

こんにちは、個人開発者のttokunagaです。

2026年11月はChatGPT Pro 20XとClaude Proを2契約ずつ使う構成にしました。今回は、11月のCodexとClaude Codeの利用量をAPI料金に換算します。

集計できた利用量は合計 **約1,066.13億トークン**、API参考換算は **\$21,665.72** でした。Codexは11月30日（UTC）の公式値が未反映のため、取得時点の速報値です。

## 🤖 2026年11月のAI利用構成

| サービス | サブスク月額 |
| --- | ---: |
| ChatGPT Pro 20X | 30,000円 |
| ChatGPT Pro 20X | 30,000円 |
| Claude Pro（iOS） | 3,000円 |
| Claude Pro（iOS） | 3,000円 |
| **合計** | **66,000円** |

円建ての月額は前回と同じ単価で計算しました。API換算額との比較には、ChatGPT Pro 20Xを1契約あたり \$200、Claude Proを1契約あたり \$22 として、合計 \$444 を使います。

## 💸 API換算の前提条件

[AI Usage](https://github.com/ttokunaga-ja/aiUsage)で集計しました。CodexはUTC、Claude Codeは日本時間で11月分を集計しています。

## 📊 Codexの利用量：約954億トークン、API参考換算額:約17,900ドル、割引率:97.8パーセント

公式日別総量は11月29日（UTC）までで、2アカウント合計 **94,503,787,965トークン** でした。11月30日の取得済みログ **859,111,625トークン** を加え、今回の集計は **95,362,899,590トークン** です。モデル内訳を算出できない 32,134,671 トークンはAPI参考換算と入出力の割合から除きました。

### モデル別API換算

同じUTC日の保存ログの構成比で公式総量を配分し、API参考換算額を算出しました。

| モデル | トークン数 | API参考換算 |
| --- | ---: | ---: |
| GPT-6.2 Sol | 57,651,119,735 | \$10,114.41 |
| GPT-6.1 Sol | 15,499,540,556 | \$3,242.31 |
| GPT-6.1 Terra | 11,844,959,498 | \$1,342.96 |
| GPT-6 Sol | 5,477,759,548 | \$1,447.49 |
| GPT-6 Luna | 2,791,830,853 | \$42.96 |
| GPT-6.2 Astra | 2,057,086,607 | \$1,693.50 |
| 内訳不明 | 32,134,671 | — |
| GPT-6 Astra | 7,410,592 | \$15.55 |
| Daybreak Blue | 1,057,530 | \$1.21 |
| **合計** | **95,362,899,590** | **\$17,900.38** |

### 入出力・キャッシュの割合

| 区分 | 割合 |
| --- | ---: |
| 通常入力 | 2.49% |
| キャッシュ入力 | 97.25% |
| 出力 | 0.27% |
| キャッシュ出力 | 0.00% |

### 利用状況の画像

11月のCodex利用状況を、2アカウントの週別画面で示します。対象は11月2日・9日・16日・23日に始まる4週間です。

#### アカウントA

![CodexのアカウントA、11月2日開始の週、137.3億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-a-weekly-token-usage-2026-11-02.png)

![CodexのアカウントA、11月9日開始の週、22.3億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-a-weekly-token-usage-2026-11-09.png)

![CodexのアカウントA、11月16日開始の週、45.5億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-a-weekly-token-usage-2026-11-16.png)

![CodexのアカウントA、11月23日開始の週、307.1億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-a-weekly-token-usage-2026-11-23.png)

#### アカウントB

![CodexのアカウントB、11月2日開始の週、8.3億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-b-weekly-token-usage-2026-11-02.png)

![CodexのアカウントB、11月9日開始の週、102.6億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-b-weekly-token-usage-2026-11-09.png)

![CodexのアカウントB、11月16日開始の週、161.6億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-b-weekly-token-usage-2026-11-16.png)

![CodexのアカウントB、11月23日開始の週、160.3億トークン](/images/2026-12-01-ai-model-stack-cost-breakdown-2026-11/codex-account-b-weekly-token-usage-2026-11-23.png)

---

## 🤖 Claude Codeの利用量：約113億トークン、API参考換算額:約3,765ドル、割引率:98.8パーセント

保存ログで確認できた利用量は **11,250,515,184トークン** でした。

### モデル別API換算

| モデル | トークン数 | API参考換算 |
| --- | ---: | ---: |
| Claude Opus 5.5 | 8,771,163,508 | \$2,994.79 |
| Claude Sonnet 5.5 | 2,130,385,172 | \$470.88 |
| Claude Fable 5.2 | 348,479,562 | \$299.64 |
| Claude Haiku 5.5 | 486,942 | \$0.03 |
| **合計** | **11,250,515,184** | **\$3,765.34** |

### 入出力・キャッシュの割合

| 区分 | 割合 |
| --- | ---: |
| 通常入力 | 0.00% |
| キャッシュ入力 | 97.91% |
| 出力 | 0.20% |
| キャッシュ出力 | 1.89% |

---

## 📉 API換算額とサブスク支出

| サービス | 11月のAPI参考換算 | 11月のサブスク月額 |
| --- | ---: | ---: |
| Codex ／ ChatGPT Pro 20X（2契約） | \$17,900.38 | 60,000円 |
| Claude Code ／ Claude Pro（2契約） | \$3,765.34 | 6,000円 |
| **合計** | **\$21,665.72** | **66,000円** |

換算額は単価を適用できた記録の合計です。比較用の月額を \$444.00 とすると、今回のAPI参考換算額に対して **約97.95%OFF相当** です。

:::details 今回使用したモデルのAPI単価（100万トークンあたり、USD）

| モデル | 入力 | キャッシュ入力 | 出力 | キャッシュ出力 |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | \$2 / \$4 | \$0.1 / \$0.2 | \$10 / \$15 | \$2.5 / \$5 |
| GPT-6.1 Sol | \$2 / \$4 | \$0.1 / \$0.2 | \$10 / \$15 | \$2.5 / \$5 |
| GPT-6.1 Terra | \$1 / \$2 | \$0.05 / \$0.1 | \$5 / \$7.5 | \$1.25 / \$2.5 |
| GPT-6 Sol | \$2 / \$4 | \$0.2 / \$0.4 | \$10 / \$15 | \$2.5 / \$5 |
| GPT-6 Luna | \$0.1 / \$0.2 | \$0.01 / \$0.02 | \$0.5 / \$0.75 | \$0.125 / \$0.25 |
| GPT-6.2 Astra | \$8 / \$16 | \$0.4 / \$0.8 | \$40 / \$60 | \$10 / \$20 |
| GPT-6 Astra | \$10 / \$20 | \$1 / \$2 | \$50 / \$75 | \$12.5 / \$25 |
| Daybreak Blue（GPT-5.6 Sol単価） | \$4 / \$8 | \$0.4 / \$0.8 | \$20 / \$30 | \$5 / \$10 |
| Claude Opus 5.5 | \$4 | \$0.2 | \$20 | \$5 / \$8 |
| Claude Sonnet 5.5 | \$2 | \$0.1 | \$10 | \$2.5 / \$4 |
| Claude Fable 5.2 | \$8 | \$0.2 | \$40 | \$10 / \$16 |
| Claude Haiku 5.5 | \$0.1 / \$0.5 | \$0.01 / \$0.05 | \$0.5 / \$2.5 | \$0.125 / \$0.2 / \$0.625 / \$1 |

GPTの2値は通常／長文、Claudeのキャッシュ出力は5分／1時間の順です。Claude Haiku 5.5は入力10万トークン以下／超の順に併記しています。
:::

---

## 📰 2026年11月のAIニュースと所感

### 1位：Anthropicが史上最大規模のIPOを実施

11月19日、AnthropicはNasdaqに上場しました。IPOの売出総額は追加売出しを含めて約935億ドルで、そのうち約916億ドルをAnthropicが受け取りました。大規模な資金調達を経て、計算資源の確保と収益化をどう進めるかに注目しています。 ([Anthropicの発表](https://www.anthropic.com/news/ipo-close)・[Reutersの報道](https://www.investing.com/news/stock-market-news/factboxanthropic-shatters-record-books-with-81-billion-blockbuster-ipo-5039149))

### 2位：OpenAIがGPT-6.2 Astra・Solを公開

11月17日、OpenAIはGPT-6.2 AstraとSolをAPIで公開しました。Astraは長いタスクでの推論やツール利用の効率を改善し、SolはAstraより低い単価でコーディングやエージェントの処理に使えます。多数のタスクを回すときに、難しい処理と定型処理でモデルを使い分けやすくなります。 ([OpenAIの発表](https://openai.com/index/introducing-gpt-6-2-astra-sol/))

### 3位：AnthropicがAIの再帰的自己改善を制限

11月30日、Anthropicは、最先端の新モデルを訓練してから14日間、次世代モデルの能力向上を目的とする研究に投入しない方針を示しました。また、安全性とセキュリティの改善に時間を確保するため、次期モデルの事前学習を2027年1月まで延期しました。AIを使ったAI開発が進むなか、評価に必要な時間を開発計画に組み込んだ例です。 ([Dario Amodeiの寄稿](https://darioamodei.com/post/we-must-pace-the-frontier-part-2))

### 4位：Gemini 4 Carbon・Hydrogen・Neonの展開

11月10日〜18日にかけて、Googleは10日に長い推論向けのCarbon、16日にエージェントの高速処理向けのHydrogen、18日に低コストで使えるNeonを展開しました。タスクごとに推論性能、応答速度、API費用を比較しやすくなり、同じ価格帯のモデル間の競争にも注目しています。 ([Carbonの発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)・[Hydrogenの発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)・[Neonのモデル資料](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-neon))

### 5位：NVIDIAの四半期売上が倍増、CEOが辞任後に復帰

11月17日、NVIDIAは四半期売上高が前年同期比103%増の1,158億ドルだったと発表しました。AI向け需要が拡大する一方、CEOのジェンスン・フアンは12日に辞任し、23日に取締役会がCEOへの復帰を発表しました。 ([決算発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx)・[辞任の発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-CEO-Transition/default.aspx)・[復帰の発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/default.aspx))

---

## 💡 まとめ

11月の取得分をAPI料金に換算すると、Codexは **\$17,900.38**、Claude Codeは **\$3,765.34** でした。ChatGPT Pro 20XとClaude Proを2契約ずつ利用する構成の月額は、合計 **66,000円** です。

## 参考資料

- [前回の10月分の記事](https://zenn.dev/t_tokunaga/articles/2026-11-01-ai-model-stack-cost-breakdown-2026-10)
- [AI Usageの集計仕様](https://github.com/ttokunaga-ja/aiUsage#集計と単価)
- [OpenAI API料金](https://developers.openai.com/api/docs/pricing)
- [Claude API料金](https://platform.claude.com/docs/en/about-claude/pricing)
- [ChatGPT Proの月額](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)
