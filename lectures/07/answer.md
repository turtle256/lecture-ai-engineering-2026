# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.  
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
```
  
- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
  
- STEP 4 の `cloudfront_distribution_id`："E27DYT5RQRZH8Z"
  
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T13:53:01.935000+00:00 2026/12/02/[$LATEST]fb0be9798bd642ea9fcb3585d4d5b415 Using model: us.amazon.nova-lite-v1:0
2026-12-02T13:53:07.421000+00:00 2026/12/02/[$LATEST]fb0be9798bd642ea9fcb3585d4d5b415 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、AIモデルのデータは2022年までの情報に限定されており、リアルタイムのデータにアクセスすることはできません。明日の関東地方の天気については、天気予報サイトや気象アプリ、NHKなどの放送局のウェブサイトで確認することをお勧めします。\n\n一般的に、天気予報は日々変化するため、最新の情報を得ることが重要です。以下のようなウェブサイトやアプリも参考にすると良いでしょう：\n\n- 天気予報サイト: 天気.jp, Yahoo!天気, ウェザーニュース\n- 気象庁のウェブサイト\n- スマートフォンの天気アプリ\n\nこれらのリソースを利用すれば、最新かつ詳細な天気情報を得ることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 157, "totalTokens": 167, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T13:53:07.436000+00:00 2026/12/02/[$LATEST]fb0be9798bd642ea9fcb3585d4d5b415 REPORT RequestId: cbd95d6e-1a6c-4fcd-94f0-040a5701f27a    Duration: 7360.44 ms    Billed Duration: 7704 ms       Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 343.32 ms
2026-12-02T13:53:36.905000+00:00 2026/12/02/[$LATEST]fb0be9798bd642ea9fcb3585d4d5b415 Using model: us.amazon.nova-lite-v1:0
2026-12-02T13:53:39.027000+00:00 2026/12/02/[$LATEST]fb0be9798bd642ea9fcb3585d4d5b415 Bedrock response: {"output": {"message": {"content": [{"text": "2022年の日本の内閣総理大臣は、岸田文雄（きしだ ふみお）でした。岸田文雄は自由民主党所属で、2021年10月4日に第100代内閣総理大臣として就任し、2022年も引き続きその役職にありました。\n\n岸田文雄は、福田康夫内閣で総務大臣、菅義偉内閣で外務大臣を務めた経験があります。総理大臣就任後は、新型コロナウイルス対策や経済政策、外交政策などに取り組んできました。\n\n総理大臣の任期は通常4年ですが、総選挙や内閣総辞職などにより任期が短縮される場合もあります。最新の情報については、政府の公式ウェブサイトやニュースサイトなどで確認することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 185, "outputTokens": 199, "totalTokens": 384, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T13:53:39.035000+00:00 2026/12/02/[$LATEST]fb0be9798bd642ea9fcb3585d4d5b415 REPORT RequestId: cf5a63c7-da2d-4fff-8038-84279a28cc73    Duration: 2130.05 ms    Billed Duration: 2131 ms       Memory Size: 128 MB     Max Memory Used: 92 MB
```

- 気づき・疑問：従量制のサービスを使うのは落ち着かない。  
デプロイ前にemailをマスクしたのに仮パスワードの通知が来た辺りの仕組みがよくわからなかった。  

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装   
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
・動作
　　時刻：2026/12/02 22:53  　　
　　使ったモデル：us.amazon.nova-lite-v1:0  
　　トークン数：入力：195,出力：356  計：551
　　実行時間：9,490秒  
 ・公開範囲：チャット画面のURLは、知っていればログイン前でもアクセスできる。ただし、AIへの質問にはAmazon Cognitoによるログインが必要。新規サインアップは一般利用者に許可されておらず、Terraformのallowed_emailsに設定されたメールアドレスの利用者のみがアカウントを作成され、ログインできる。したがって、画面自体は公開されていても、AIの利用は認証された利用者に制限されている。  
 ・構成：  
### 構成
`terraform state list`を実行し、チャットアプリを構成するAWSリソースを確認した。

| 役割 | AWSサービス | 主なTerraformリソース |
|---|---|---|
| 画面配信 | CloudFront | `aws_cloudfront_distribution.website` |
| 静的ファイル保存 | S3 | `aws_s3_bucket.website` |
| ユーザー認証 | Cognito | `aws_cognito_user_pool.chatbot` |
| ユーザー管理 | Cognito | `aws_cognito_user.allowed[0]` |
| API受付 | API Gateway | `aws_api_gateway_rest_api.chatbot` |
| API認証 | API Gateway | `aws_api_gateway_authorizer.cognito` |
| バックエンド処理 | Lambda | `aws_lambda_function.chat` |
| AI回答生成 | Bedrock | LambdaからAPI経由で呼び出し |
| ログ管理 | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |
| アクセス権限管理 | IAM | `aws_iam_role.chat_lambda` |
・月額試算：　　
| 項目 | 設定値 |
|---|---|
| 利用者数 | 500人 |
| 1人あたり質問数 | 30回/日 |
| 利用日数 | 20日/月 |
| 月間質問数 | 300,000回 |
| 使用モデル | `us.amazon.nova-lite-v1:0` |
| 入力トークン数（平均） | 97.5 tokens/回 |
| 出力トークン数（平均） | 178 tokens/回 |
| 入力単価 | $0.06 / 100万tokens |
| 出力単価 | $0.24 / 100万tokens |

推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）

```text
= 300,000 × (97.5 × 0.06 / 1,000,000
           + 178 × 0.24 / 1,000,000)

= 300,000 × (0.00000585 + 0.00004272)

= $14.571 / 月
```
**推論の月額：約14.57 USD**

- AI ツールを使った箇所と、自分で確かめた範囲：回答の導出とmarkdownの出力をAI/出力内容の確認を自分
- 気づき・疑問：デプロイ/公開はコストやサービス品質に関わる重要部分なので自動化とダブルチェックが必要と感じた  

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：chatのモデルを変更した際の変化を確認するため。  
- plan の差分（最後の行と、変わるリソース）：model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"  
- 変更の前後の結果（同じ質問での違い）：  
質問（両モデル共通）：

> RAGとFine-Tuningの違いを、それぞれの用途を含めて3行以内で説明してください。

#### 比較結果

| 項目 | Nova Lite（変更前） | Nova Micro（変更後） |
|---|---|---|
| 入力トークン | 23 | 23 |
| 出力トークン | 83 | 91 |
| 合計トークン | 106 | 114 |
| Lambda実行時間 | 5.518秒 | 6.381秒 |
| Lambda初期化時間 | 358.47ms | 488.50ms |

両モデルとも同じ質問に対して、正しい回答を生成した。
Nova Liteは具体的な利用例を挙げ、Nova MicroはRAGとFine-Tuningの仕組みを簡潔に説明した。
Nova Microの出力トークン数は83から91に増加し、Lambda実行時間も5.518秒から6.381秒に増加した。
- 戻し方と、戻した結果：terraform.tfvarsのモデルの記載を元に戻し、plan,applyを実行し、正常に動作することを確認した。      

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
