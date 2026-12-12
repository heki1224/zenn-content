---
title: "DeepSeek Harness（dsh）をDeepInfraで動かしている。安いし速い"
emoji: "🐳"
type: "tech"
topics: ["deepseek", "deepinfra", "llm", "aiagent", "コーディングエージェント"]
published: true
---

DeepSeek Harness（コマンド名は`dsh`）を、DeepInfra経由で動かしている。

結論から言うと、使い勝手がよい。安い、速い、サブスクの利用枠を気にしなくていい。この3つがそろっている。

## なぜDeepInfraか

安いから。

コーディングエージェントはトークンを大量に使う。公式のサブスクリプションには利用制限があって、集中して使いたいときに止まることがある。API従量課金にするとサブスクの枠は関係なくなるが、公式APIだと料金が気になる。

DeepInfraはその中間で、従量課金なのに安い。使った分だけ払えばいい。

## 料金を並べてみる

2026年12月時点の公式ページの数字。単位は100万トークンあたりのUSD。

**V4-Pro（0813）**

| 提供元 | 入力 | キャッシュ入力 | 出力 |
|---|---|---|---|
| DeepInfra（Standard） | $1.30 | $0.10 | $2.60 |
| DeepInfra（Flex） | $1.04 | $0.08 | $2.08 |
| DeepSeek公式API（ピーク） | $1.32 | $0.044 | $3.96 |
| DeepSeek公式API（オフピーク） | $0.66 | $0.022 | $1.98 |

**Flash系**

| 提供元 / モデル | 入力 | キャッシュ入力 | 出力 |
|---|---|---|---|
| DeepInfra / V4.1-Flash-1017 | $0.098（定価$0.20） | $0.0029（定価$0.006） | $0.294（定価$0.60） |
| DeepInfra / V4-Flash-0731 | $0.06 | $0.015 | $0.18 |
| DeepSeek公式API / V4.1-Flash-1017（ピーク） | $0.30 | $0.006 | $1.20 |
| DeepSeek公式API / V4.1-Flash-1017（オフピーク） | $0.15 | $0.003 | $0.60 |

DeepInfraのV4.1-Flash-1017は51%オフの割引中。定価はカッコ内。終了日はいまのところ表示されていない。ちなみにV4-Flash-0731は割引の表示がないが、まだAPIでは使える。

V4-Proはオフピークなら公式のほうが安い。V4.1-Flash-1017は今の割引価格なら、どの時間帯でもDeepInfraのほうが安い。ただ、割引が終わると話が変わる。公式のオフピークと比べて、入力は$0.15に対して$0.20、キャッシュ入力は$0.003に対して$0.006。出力は$0.60で同額。そこは気にしている。

公式のピーク時間は中国の祝日を除く月〜金のUTC 01:00〜04:00と06:00〜10:00。日本時間だと10時〜13時と15時〜19時で、ちょうど日中の作業時間に重なる。自分の場合は昼間にエージェントを回すことが多いので、ほぼピーク料金になる。そこが効いている。

他の推論プロバイダも見たが、FireworksはV4-Pro-0813のサーバーレス提供を9月25日から順次終了していて、比較から外した。

## DeepSeek Harnessの話

DeepSeek Harnessは、DeepSeekが出しているMITライセンスのエージェントハーネス。まだ開発者プレビューで、READMEには互換性を壊す変更が入ると明記されている。リリースは0.2.x系がalpha、rcの順で細かく出ていて、GitHub上は全部Pre-release扱い。

自分が使っているのは`0.2.2-rc.5`。もう`0.3.0-alpha.1`も出ている。npmのdist-tagは`latest`が`0.2.2-rc.5`、`alpha`が`0.3.0-alpha.1`で、普通にインストールすると0.2系が入る。バージョンの話は変わっていくので、使うときはリリースノートを見てもらったほうがいい。

DeepSeek Harnessはプラグイン構成になっている。モデルのアダプタもツールもエージェントループも、全部プラグイン。

少し面倒なのがアップデート。本体を上げると、プラグイン側も合わせて更新しないと動かないことがある。ただ、`engines.dsh`で互換バージョンを宣言できるようにもなっていて、動く範囲ならそのまま使える。自分はついでにまとめて上げてしまう。

最近はDeepSeek公式アカウントとの連携も強化されている。設定画面も結構変わるので、アップデートするときはリリースノートを確認している。

## DeepInfraにつなぐ手順（概要）

DeepInfraがブログで手順を公開している。検証したバージョンは`0.1.1-rc.2`なので、いまのバージョンでは画面や項目が変わっているかもしれない。それでも流れはだいたい同じで、次のとおり。

1. `npx @deepseek-ai/dsh web`で起動する。Web UIは`http://127.0.0.1:3080`。
2. Settings → Models → 追加ボタン → `Custom model API` で次の値を入れる。

| 項目 | 値 |
|---|---|
| Provider ID | `deepinfra` |
| Base URL | `https://api.deepinfra.com/v1/openai` |
| API protocol | `openai-completions` |
| Model ID | `deepseek-ai/DeepSeek-V4.1-Flash-1017` |
| API key | DeepInfraのトークン |

カスタムプロバイダはモデルを1つ以上入れないと登録できない。Provider IDは登録後に変えられないので、変えたければ作り直しになる。最初に決めておく。

3. フォームにない設定はプロファイルの設定ファイルで足す。自分の環境では`~/.dsh/profiles/web/cordis.patch.yml`。設定ファイルは`- id:`と`config:`を持つリスト形式になっている。設定ファイルを書くと、そのエントリーの`config`は丸ごと置き換わる。すでにほかのプロバイダを設定している場合は、既存の設定を残して書き足すこと。

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      deepinfra:
        displayName: DeepInfra
        apiKeyEnv: DEEPINFRA_API_KEY
        api: openai-completions
        baseURL: https://api.deepinfra.com/v1/openai
        # 明示的に書いている。入れなくても動いたが、後から特定のエラーを
        # 疑うときの切り分けが楽になるので残している。
        compat:
          supportsDeveloperRole: false
          maxTokensField: max_tokens
        models:
          - id: deepseek-ai/DeepSeek-V4.1-Flash-1017
            name: V4.1-Flash-1017
            input:
              - text
              - image
            contextWindow: 1048576
            maxTokens: 393216
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: deepinfra
    model: deepseek-ai/DeepSeek-V4.1-Flash-1017
```

`agent-default-model`は、新しいセッションで使うモデルの既定値。Web UIのモデル選択からも変えられる。

`apiKeyEnv`に書いた名前（この例だと`DEEPINFRA_API_KEY`）は、優先順位の高い順に`~/.dsh/.credentials.yaml`、起動したときの環境変数、`./.env`、`~/.dsh/.env`のどれかから引く。どれにもなければ`MISSING_CREDENTIAL`になる。

自分は`.credentials.yaml`に入れている。こちらのほうがdshを起動する場所を選ばない。

4. Web UIでDeepInfraのV4.1-Flash-1017を選んで、軽く話しかけてみる。応答が返って、DeepInfraの利用履歴にもリクエストが出ていれば接続できている。

`dsh --profile headless`で確かめたくなるが、このプロファイルは保存済みの認証情報を読まない。環境変数か`.env`に入れているときだけ使えるので、Web版で`.credentials.yaml`に入れた場合は、headlessで叩いても認証で止まる。headlessでも保存済みの認証情報を使いたいときは、公式READMEの手順で`credentials`、`authorization`、`deepseek-account`の3つをまとめて有効に戻す。

詰まりやすいのはエラーの読み分け。401は認証、`developer`や`max_completion_tokens`を含む400はcompatの設定、429の`engine_overloaded`はプロバイダ側の混雑。

自分は`engine_overloaded`の429に何度も当たっている。DeepInfraのブログでも、同じキーでV4-Flashは通るのにV4-Proだけ429になった例が書かれている。料金は従量課金でも、混雑で弾かれることはある。

## 使ってみて

速い。安い。サブスクの利用枠を気にしなくていい。

エージェントを長時間回す使い方だと、この3つが効く。利用枠の残りを気にしなくていいのは、思ったより快適だった。

同じような構成を試している人がいたら、設定まわりの話も聞いてみたい。

## 参考

- [deepseek-ai/deepseek-harness（GitHub）](https://github.com/deepseek-ai/deepseek-harness)
- [DeepSeek Harness Releases](https://github.com/deepseek-ai/deepseek-harness/releases)
- [DeepSeek API Docs: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)
- [DeepInfra: DeepSeek models](https://deepinfra.com/deepseek)
- [DeepInfra: DeepSeek V4 Pro Pricing (0813)](https://deepinfra.com/blog/deepseek-v4-pro-pricing-guide-2026-providers-cost-analysis)
- [DeepInfra: DeepSeek Harness Review](https://deepinfra.com/blog/deepseek-harness-review)
- [DeepInfra: Rate limits](https://docs.deepinfra.com/account/rate-limits)
- [Fireworks AI: DeepSeek-V4-Pro-0813](https://fireworks.ai/models/deepseek-ai/deepseek-v4-pro-0813)
