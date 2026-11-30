---
title: "個人開発のAI利用構成（2026年11月）と2026年10月の利用額をAPI換算する"
emoji: "💸"
type: "tech"
topics: ["ai", "openai", "codex", "claude", "個人開発"]
published: false
---

こんにちは、個人開発者のttokunagaです。

2026年11月はChatGPT Pro 20XとClaude Proを2契約ずつ使う構成にしました。この構成の月額と、2026年10月のCodexとClaude Codeの利用量をAPI料金に換算した金額を比較します。

10月の利用量は合計 **約1,229.93億トークン** でした。今回の集計範囲でのAPI参考換算は **\$24,873.00** です。

## 🤖 2026年11月のAI利用構成

| サービス | サブスク月額 |
| --- | ---: |
| ChatGPT Pro 20X | 30,000円 |
| ChatGPT Pro 20X | 30,000円 |
| Claude Pro（iOS） | 3,000円 |
| Claude Pro（iOS） | 3,000円 |
| **合計** | **66,000円** |

円建ての月額は前回と同じ単価で計算しました。API換算額との比較には、ChatGPT Pro 20Xを1契約あたり \$200、Claude Proを1契約あたり \$22 として、合計 \$444 を使います。

### 11月のCodexの週別利用状況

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

## 💸 API換算の前提条件

Macのログに加え、SSHで研究室PCと個人PCのWindows・WSL環境から取得した利用量の記録を [AI Usage](https://github.com/ttokunaga-ja/aiUsage) に取り込み、重複を除いて集計しました。対象は2026年10月1日から11月1日直前までで、CodexはUTC、Claude Codeは日本時間で区切っています。

Codexは2アカウントの公式日別総量を合算し、同じアカウントの総量を複数端末から取得した場合は一度だけ数えました。同じUTC日の保存ログにおけるモデル・入出力・キャッシュの構成比で公式総量を配分し、API料金を推計しました。Claude Codeは保存ログを応答単位で集計しました。換算にはAI Usageに同梱された10月分の比較用Standard API単価を使用しました。GPTの長文単価とClaudeのキャッシュ保持時間別の単価を適用し、Daybreak BlueはGPT-5.6 Solの単価で換算しました。

## 📊 Codexの利用量

公式の日別利用量の合計は **113,031,473,158トークン** でした。Macと研究室PCで確認したアカウントが **112,099,661,030トークン**、個人PCのWSLで確認した別アカウントが **931,812,128トークン** です。

### モデル別API換算

| モデル | トークン数 | API参考換算 |
| --- | ---: | ---: |
| GPT-6.1 Sol | 75,717,503,675 | \$15,799.92 |
| GPT-6 Sol | 18,250,340,391 | \$4,787.63 |
| GPT-6 Luna | 13,352,535,698 | \$200.38 |
| GPT-6.1 Terra | 5,075,958,269 | \$586.81 |
| Daybreak Blue | 486,719,934 | \$318.75 |
| GPT-6 Astra | 148,415,191 | \$219.17 |
| **合計** | **113,031,473,158** | **\$21,912.66** |

### 入出力・キャッシュの割合

| 区分 | 割合 |
| --- | ---: |
| 通常入力 | 2.70% |
| キャッシュ入力 | 96.96% |
| 出力 | 0.35% |
| キャッシュ出力 | 0.00% |

## 🤖 Claude Codeの利用量

保存ログで確認できた利用量は **9,961,360,400トークン** でした。前回の記事では **10,797,316,127トークン** と報告しました。今回取得したログでは差分の **835,955,727トークン** を再現できなかったため、確認できた分を換算しました。

### モデル別API換算

| モデル | トークン数 | API参考換算 |
| --- | ---: | ---: |
| Claude Opus 5.5 | 9,935,350,480 | \$2,954.79 |
| Claude Sonnet 5.5 | 26,009,920 | \$5.54 |
| **合計** | **9,961,360,400** | **\$2,960.34** |

### 入出力・キャッシュの割合

| 区分 | 割合 |
| --- | ---: |
| 通常入力 | 0.00% |
| キャッシュ入力 | 98.99% |
| 出力 | 0.16% |
| キャッシュ出力 | 0.85% |

## 📉 API換算額とサブスク支出

| サービス | 10月のAPI参考換算 | 11月構成のサブスク月額 |
| --- | ---: | ---: |
| Codex ／ ChatGPT Pro 20X（2契約） | \$21,912.66 | 60,000円 |
| Claude Code ／ Claude Pro（2契約） | \$2,960.34 | 6,000円 |
| **合計** | **\$24,873.00** | **66,000円** |

11月構成の月額を \$444 として比べると、10月のAPI参考換算に対して **約98.21%OFF相当** です。

## 📰 2026年11月のAIニュースと所感

### 1位　Anthropicが史上最大規模のIPOを実施

11月19日｜経営・資本市場｜重要度 100 / 100

AnthropicはNasdaqに上場しました。IPOの売出総額は追加売出しを含めて約935億ドルで、そのうち約916億ドルをAnthropicが受け取りました。大規模な資金調達を経て、計算資源の確保と収益化をどう進めるかに注目しています。[Anthropicの発表](https://www.anthropic.com/news/ipo-close)・[Reutersの報道](https://www.investing.com/news/stock-market-news/factboxanthropic-shatters-record-books-with-81-billion-blockbuster-ipo-5039149)

### 2位　OpenAIがGPT-6.2 Astra・Solを公開

11月17日｜LLM・コーディング｜重要度 98 / 100

OpenAIはGPT-6.2 AstraとSolをAPIで公開しました。Astraは長いタスクでの推論やツール利用の効率を改善し、SolはAstraより低い単価でコーディングやエージェントの処理に使えます。多数のタスクを回すときに、難しい処理と定型処理でモデルを使い分けやすくなります。[OpenAIの発表](https://openai.com/index/introducing-gpt-6-2-astra-sol/)

### 3位　AnthropicがAIの再帰的自己改善を制限

11月30日｜AGI・AI安全性｜重要度 97 / 100

Anthropicは、最先端の新モデルを訓練してから14日間、次世代モデルの能力向上を目的とする研究に投入しない方針を示しました。また、安全性とセキュリティの改善に時間を確保するため、次期モデルの事前学習を2027年1月まで延期しました。AIを使ったAI開発が進むなか、評価に必要な時間を開発計画に組み込んだ例です。[Dario Amodeiの寄稿](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

### 4位　Gemini 4 Carbon・Hydrogen・Neonの展開

11月10〜18日｜LLM・推論効率｜重要度 94 / 100

Googleは10日に長い推論向けのCarbon、16日にエージェントの高速処理向けのHydrogen、18日に低コストで使えるNeonを展開しました。タスクごとに推論性能、応答速度、API費用を比較しやすくなり、同じ価格帯のモデル間の競争にも注目しています。[Carbonの発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)・[Hydrogenの発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)・[Neonのモデル資料](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/4-neon)

### 5位　NVIDIAの四半期売上が倍増、CEOが辞任後に復帰

11月12〜23日｜半導体・経営｜重要度 91 / 100

NVIDIAは17日、四半期売上高が前年同期比103%増の1,158億ドルだったと発表しました。AI向け需要が拡大する一方、CEOのジェンスン・フアンは12日に辞任し、23日に取締役会がCEOへの復帰を発表しました。[決算発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx)・[辞任の発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-CEO-Transition/default.aspx)・[復帰の発表](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Board-Reinstates-Jensen-Huang-as-President-CEO-and-Board-Director/default.aspx)

## 💡 まとめ

10月のAPI参考換算はCodexが **\$21,912.66**、Claude Codeが **\$2,960.34** でした。11月はChatGPT Pro 20XとClaude Proを2契約ずつ、月額合計 **66,000円** の構成で利用しました。

## 参考資料

- [前回の10月分の記事](https://zenn.dev/t_tokunaga/articles/2026-11-01-ai-model-stack-cost-breakdown-2026-10)
- [AI Usageの集計仕様](https://github.com/ttokunaga-ja/aiUsage#集計と単価)
- [OpenAI API料金](https://developers.openai.com/api/docs/pricing)
- [Claude API料金](https://platform.claude.com/docs/en/about-claude/pricing)
- [ChatGPT Proの月額](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)
