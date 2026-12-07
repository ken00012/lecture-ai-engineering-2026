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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`："EC08HGI2IQMOR"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "「Amazon Bedrock」は、Amazon Web Services (AWS) が提供するサービスであり、主に機械学習モデルの構築、デプロイ、およびスケーリングを容易にするためのプラットフォームです。AWS Bedrockは、開発者が人工知能（AI）と機械学習（ML）の機能を効率的に活用できるようにするツールとサービスを提供します。\n\n主な特徴には以下が含まれます：\n\n1. **高度なモデルの利用**: 開発者は、Amazon Bedrockを通じて、幅広い機械学習モデル（大規模言語モデルを含む）にアクセスできます。これにより、特定のタスクや業界のニーズに合わせてモデルを選択・カスタマイズすることが可能になります。\n\n2. **簡単なデプロイメント**: Bedrockは、モデルのデプロイメントを簡素化し、開発者が迅速かつ簡単にAI機能をアプリケーションに統合できるようにします。\n\n3. **スケーラビリティ**: クラウドベースのサービスとして、Bedrockは高度なスケーリング機能を提供し、アプリケーションの負荷に合わせて容易にリソースを調整できます。\n\n4. **セキュリティとコンプライアンス**: AWSの強力なセキュリティ機能を活用し、データの保護とプライバシーを維持することが可能です。\n\n5. **統合性**: AWSの他のサービス（例：SageMaker、Lambdaなど）とシームレスに統合され、開発者がより複雑なワークフローを構築できるようにサポートします。\n\nこのサービスは、エンタープライズからスタートアップまで、幅広い開発者がAI技術を活用し、革新的なアプリケーションやサービスを構築・展開するのに役立ちます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 376, "totalTokens": 383, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 9b13458b-3119-4f97-8454-52017fb6a783    Duration: 4235.27 ms     Billed Duration: 4593 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 357.01 ms
```

- 気づき・疑問：
  - ターミナルからだけでもS3やAmazon Bedrockなどのシステムを設定し、使えるということに気づいた。
  - 前提として、認証は行わないと会話ができないということがわかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイ後、ログインして質問を送り、回答・ログ・ログイン前の API 応答を確認した
- AI ツールを使った箇所と、自分で確かめた範囲：記録の整理と月額試算に使用。ログの数値と Terraform の定義を照合した
- 気づき・疑問：
意外と応答に時間がかかっていることがわかった。様々な要素が組み合わされて構成されているということがわかった。

### 基礎の記録

#### 動作

- 確認した日時：2026/12/07 16:50頃
- 使ったモデル（`terraform output model_id`）：`us.amazon.nova-lite-v1:0`
- `usage` の入力トークン数 / 出力トークン数：7 / 376（合計 383）
- Lambda の `REPORT`（Duration / Billed Duration / Max Memory Used）：4235.27 ms / 4593 ms / 90 MB（割り当て 128 MB、Init Duration 357.01 ms）
- 回答が返ったか、気づいたこと：回答が返り、ログにモデル ID・usage・実行時間が記録された

#### 公開範囲

- 画面：URL を知っていれば誰でも画面を開ける（URL は安全のため記載しない）
- サインアップ：利用者自身のサインアップは不可。`allowed_emails` に指定され、招待されたアドレスでログインする
- ログイン前にできること / できないこと：画面は開けるがチャットは利用できない。認証なしの API 呼び出しは `HTTP/2 401`
- ログイン後にできること：招待された利用者は質問を送り、回答を受け取れる

#### 構成

| 役割 | AWS サービス | `terraform state list` の主な項目 |
|---|---|---|
| 画面の配信 | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`、バケットの CORS・ポリシー・公開アクセス設定 |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口・認証 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、POST/OPTIONS の method・integration・response、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
| Lambda の実行権限 | IAM | `aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成 | Bedrock | Bedrock 自体のリソースはこの state に作られない。Lambda が呼び出し、権限は `aws_iam_role_policy.chat_lambda_bedrock` で設定 |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

`data.*`（例：`data.aws_region.current`、`data.aws_caller_identity.current`、`data.archive_file.chat_lambda`）は、Terraform が参照・生成するデータで、AWS に作成するリソースではありません。Terraform state 用の S3 バケットも、セットアップスクリプトが作成するため、この一覧には含まれません。

#### 月額試算（推論）

- 1 か月の利用者数 × 1 人あたりの 1 日の質問数 × 利用日数：100 人 × 10 回 × 20 日
- 1 か月の質問数：20,000 回
- 1 回あたりの入力 / 出力トークン数：入力 7 / 出力 376（記録された 1 回分を毎回の仮定として使用）
- モデル ID：`us.amazon.nova-lite-v1:0`
- 料金ページで確認した単価（[Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/)）：Standard のオンデマンド料金として、入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン（US クロスリージョン、2026-12-07 確認）
- 計算：
  - 入力：20,000 × 7 ÷ 1,000,000 × $0.06 ＝ $0.0084
  - 出力：20,000 × 376 ÷ 1,000,000 × $0.24 ＝ $1.8048
  - 推論の月額合計：約 **$1.81**
- 前提・注意：ログの 1 回分の値を毎回に当てはめた概算。会話を続ける場合は履歴が入力に加わり、入力トークン数は増える。為替・税は含めない
- 試算に含めていない料金：Lambda、API Gateway、CloudFront、S3、CloudWatch Logs など。利用量に応じた料金と無料利用枠は別途確認が必要

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-285864946906-us-east-1 を削除しました。
