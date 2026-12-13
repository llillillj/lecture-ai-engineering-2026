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
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2RTKVUELA822Y
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T11:15:06.439000+00:00 2026/12/02/[$LATEST]0b33383e98b448ac8ed3d1b088aee1ab Using model: us.amazon.nova-lite-v1:0
2026-12-02T11:15:07.785000+00:00 2026/12/02/[$LATEST]0b33383e98b448ac8ed3d1b088aee1ab Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はOpen AssistantというオープンソースのAIチャットボットモデルです。具体的には、自然言語処理技術を使用して、テキストベースの質問に回答したり、会話をしたりすることができます。オープンなコミュニティによって開発・改善が進められており、様々な用途に適応できるよう設計されています。何か質問や話したいことがありましたら、どうぞお気軽にお話しください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 91, "totalTokens": 99, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T11:15:07.800000+00:00 2026/12/02/[$LATEST]0b33383e98b448ac8ed3d1b088aee1ab REPORT RequestId: 84c5a445-10cf-47c1-9865-59fa5d08490b    Duration: 3160.29 ms    Billed Duration: 3568 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 406.92 ms
```

- 気づき・疑問：かなり分量が多く，クラウドを介して公開にするのにここまで設定が必要となると，個人での利用は難しいと感じました．また，Lambda のログに出ている `Using model: us.amazon.nova-lite-v1:0` がおそらくモデルの ID かと思うので，宿題ではこれを指定している箇所を探して調整することでモデルの変更が出来そうだと感じました．

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：　
  - 基礎：演習の手順通りに進め，チャット画面を開き，質問を送って回答を得ることができました．
  - 実装：maxTokens の値を 512 から 128 に変更し，質問「般若心経を唱えてください」を送って回答を得ることができました．
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作（1回分）
    - 時刻：2026-12-06T07:43:24.361000+00:00(UTC)，レスポンス時点
    - モデル：us.amazon.nova-lite-v1:0
    - トークン数：input 15，output 87，total 102
    - 実行時間：2764.50 ms
  - 公開範囲
    - 画面の URL：CloudFront からインターネット経由で開けるが，表示されるのはログイン画面・
    - API：`POST /chat` は Cognito の認証トークンが必要・ログイン前に呼ぶと API Gateway が 401 を返し，Lambda は呼び出されない（演習で確認済み）・CORS の `OPTIONS` はプリフライト応答で，チャット利用の認証を代替しない・
    - サインアップ：利用者自身の登録は無効・`allowed_emails` に設定したアドレスのユーザーだけが Cognito に作成され，招待される・
      - ログインする場合：Cognito で作成されたユーザーのメールアドレスとパスワードでログインでき，チャット画面を利用でき，API に質問を送って回答を得られる・
    - ログインしない場合：ログイン画面は開けるが，チャット画面を利用できず，API に質問を送って回答を得ることもできない・
  - 構成
    - CloudFront: aws_cloudfront_*
    - API Gateway: aws_api_gateway_*
    - Cognito: aws_cognito_user*
    - S3: aws_s3_*
    - Lambda: aws_lambda_(function|permission)
    - Bedrock: aws_iam_role_policy
  - 月額試算（推論料金のみ）
    - 仮定：利用者100人で1日10回，月20日利用とすると月の質問数は `100 × 10 × 20 = 20,000回` ．1回あたりのトークン数は今回のログの input 15，output 87 を使う．
    - Amazon Nova Lite の単価：入力 $0.06／100万トークン，出力 $0.24／100万トークン（Amazon Bedrock 料金ページのオンデマンド料金）
    - 計算式：`20,000 × ((15 ÷ 1,000,000 × $0.06) + (87 ÷ 1,000,000 × $0.24)) = $0.4356/月 ≒ $0.44/月`
- AI ツールを使った箇所と，自分で確かめた範囲：基本方針として，対象の設定・コードが掛かれている場所の特定，実行コマンドの調査はAIに任せ，その後の設定変更や動作確認は自分で行いました．
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：maxTokens の値を 512 から 128 に変更しました．理由は，今回のモデルはちゃんと質問に正しく答えてくれると思いますが，トークン量を減らして喋れる上限を狭めたらどのような回答になるのかガキになったからです．
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. / aws_lambda_function.chat
- 変更の前後の結果（同じ質問での違い）：質問内容「般若心経を唱えてください」．ちょうど 今回のトークンで言い切れるか言い切れないかぐらいの長さなのでこれにしました．それぞれ3階ずつ試しました
  - 前：全文は唱えてくれず，数句だけ役を唱えながら「般若心経」の内容を説明するような回答になりました．
  - 後：文章が途中で途切れてしまい，最後まで唱えられませんでした．回答としての体裁も保てていないものが多く，トークン上限よりも回答の仕方を優先させている感じ．あと，こちらでは 2/3 で，宗教的な引用は出来ませんと表示されました．
- 戻し方と、戻した結果：diff して plan して apply するだけで戻せました．質問内容「般若心経を唱えてください」．回答はちゃんと最後まで唱えられました．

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
