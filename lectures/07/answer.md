# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
     Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

     Outputs:

     api_gateway_url = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/"
     aws_account_id = "230372368594"
     aws_region = "us-east-1"
     chat_api_endpoint = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/chat"
     chat_lambda_function_name = "simplechat-chat"
     cloudfront_distribution_id = "EQS39XDYHPLP1"
     cloudfront_url = "https://d2f7wy1r9bfm6f.cloudfront.net"
     model_id = "us.amazon.nova-lite-v1:0"
     user_pool_client_id = "1aaolorkblrgr85c55vcdfukp5"
     user_pool_id = "us-east-1_ygQRUwttx"
     website_bucket_name = "simplechat-web-baac4bd38fd9acf652287d97d7"
- STEP 4 の `cloudfront_distribution_id`：
     cloudfront_distribution_id = "EQS39XDYHPLP1"     
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
     curl -i -X POST "$(terraform output -raw chat_api_endpoint)" -H 'Content-Type: application/json' -d '{"message":"hello","conversationHistory":[]}'
     HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```
     aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
     2026-12-05T16:09:21.592000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 Using model: us.amazon.nova-lite-v1:0
     2026-12-05T16:09:25.566000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちはは、日本語で「Hello」や「Hi」を意味します。これは、日本語で誰かと挨拶をするときによ く使われるフレーズです。\n\nもし、他に質問や話したいことがあれば、どうぞお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 56, "totalTokens": 60, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-05T16:09:25.568000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 REPORT RequestId: cebe0f96-4fd0-4ff0-b561-beb8cafaaa28      Duration: 5803.78 ms    Billed Duration: 6153 ms        Memory Size: 128 MB     Max Memory Used: 92 MB    Init Duration: 348.59 ms
     2026-12-05T16:10:26.711000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 Using model: us.amazon.nova-lite-v1:0
     2026-12-05T16:10:28.084000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 Bedrock response: {"output": {"message": {"content": [{"text": "\"Bedrock\" という言葉は、日本語では「岩盤」や「基盤」と訳されることがあります。この言葉は、いくつかの異なる文脈で使用されています：\n\n1. **地質学**:\n   - 地球の表面の下に広がる岩石層を指します。これは、土壌やその 他の堆積物が堆積する前に存在している固体岩石層のことです。\n\n2. **比喩的意味**:\n   - 基盤や根本的な部分を意味することも あります。例えば、組織やシステムの基盤的要素を指すことができます。\n\n3. **ゲーム**:\n   - マイクロソフトのゲームエンジン である「Bedrock Edition」は、Minecraftのバージョンのひとつです。\n\nもし特定の文脈や用途について詳しく知りたい場合は、もう少し情報を提供していただけると助かります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 66, "outputTokens": 194, "totalTokens": 260, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-05T16:10:28.086000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 REPORT RequestId: 87faf7eb-ae87-4db0-be84-15c02b6826be      Duration: 1377.87 ms    Billed Duration: 1378 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
     2026-12-05T16:10:50.085000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 Using model: us.amazon.nova-lite-v1:0
     2026-12-05T16:10:53.710000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Bedrock は、Amazon Web Services (AWS) が提供する新しい人工知能 (AI) と機械学習 (ML) サービスです。このサービスは、開発者が人工知能モデルを構築、訓練、デプロイするためのプラットフォームを提供します。\n\n### AWS Bedrockの特徴\n\n1. **汎用AIモデル**:\n   - 幅広いタスクに対応する汎用的なAIモデルを提供します。これにより、開発者は特定のタスクに対してカスタムモデルを訓練する必要なく、すでに訓練されたモデルを活用できます。\n\n2. **カスタムモデルの開発**:\n   - 開発者は、自身のデータセットを使用してカスタムAIモデルを訓練し、デプロイすることもできます。これにより、特定のビジネスニ ーズに合わせてモデルを調整することが可能です。\n\n3. **簡単なAPIインターフェース**:\n   - 開発者がAIモデルと簡単に対話できるように設計されたAPIを提供します。これにより、AI機能をアプリケーションやサービスに組み込みやすくなります。\n\n4. **安全性とコンプライアンス**:\n   - AWSの他のサービスと同様に、Bedrockは高い安全性とコンプライアンスを提供します。データの保護、アクセス管理、監査機能などが含まれます。\n\n5. **スケーラビリティ**:\n   - 高スケーラビリティをサポートし、大規模なデータセ ットや複雑なモデルを扱うことができます。これにより、大規模なアプリケーションにも適しています。\n\n### 主な機能\n\n- **モデルの訓練とデプロイ**: カスタムモデルを訓練し、簡単にデプロイできます。\n- **バッチ予測**: バッチ処理をサポートし、大量のデータに対して予測を行うことができます。\n- **リアルタイム予測**: リアルタイムでデータに対して予測を行うことができます。\n- **モデルのモニタリングと管理**: モデルのパフォーマンスを監視し、必要に応じて調整することができます。\n\n### 使用例\n\n- **自然言語処理**: テキスト分析、翻訳、感情分析などのタスクに利用できます。\n- **コンピュータービジョン**: 画像分析、オブジェクト検出、画像生成などのタスクに利用できます。\n- **カスタムアプリケーション**: ビジネス固有のニーズに合わせたAI"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 272, "outputTokens": 512, "totalTokens": 784, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-05T16:10:53.712000+00:00 2026/12/05/[$LATEST]86a7bc003ed3415aae35bfadbc6f5b98 REPORT RequestId: fc992530-6c3e-4ef1-b2a0-f2c48b66c3c4      Duration: 3626.95 ms    Billed Duration: 3627 ms        Memory Size: 128 MB     Max Memory Used: 92 MB
```
- 気づき・疑問：
     teraformを利用したため、GUIを利用する事なく環境構築が構築できた。
     画面を作成・配信するCDN、S3や認証基盤であるCognito、LLMをAPI経由で利用するAPI Gateway、Lambda、Bedrockと
     利用者から見ると大きく3つの流れがある事が分かった。
     フロントエンドとしてCDNを使い、そのコンテンツがS3にあるのは理解できましたが、入力した値がどの様にAPI側に渡されるのかが疑問だったが
     ブラウザからAPI Gatewayに入力値をポストしている事がわかった事も新たな気づきだった。
     

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     | 記録すること | 書く内容 |
     |---|---|
     | 動作 | ログで確かめたこと（時刻:2026-12-05T17:31:03、使ったモデル:us.amazon.nova-lite-v1:0、トークン数:"inputTokens": 2, "outputTokens": 32, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0、実行時間:Duration: 4370.53 ms      Billed Duration: 4710 ms）|
     | 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか: Cognitoで登録された者（今回は、作成者本人）。ログインしないと何ができないか：認証エラ−401が出力され利用できない。 |
     | 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか：下表参照 |
     | 月額試算 | 約$11.51/月　前提: 利用者 300 人 × 1 日 50 回 × 20 日 = 300,000 回。ログで確認した 1回の例: 入力 2 トークン、出力 32 トークン（`totalTokens`: 34、キャッシュ読み書き: 0）を前提とし会話数の増加も加味し入力 10,出力 90,合計 100とし推論の月額を推論（下記の資産金額参照）|

     # 役割表と構成
     | 役割 | AWS のサービス | 定義している Terraform のファイル |
     |---|---|---|
     | 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website`（`aws_cloudfront_origin_access_control.website` も関連リソース） |
     | 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（関連設定: `aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`） |
     | 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
     | API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`（ほかに CORS 用リソース） |
     | アプリの処理 | AWS Lambda（Python） | `aws_lambda_function.chat` |
     | 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | `aws_iam_role_policy.chat_lambda_bedrock`（呼び出し権限）、`aws_lambda_function.chat`（環境変数 `MODEL_ID`）。Bedrock 自体は `terraform state list` に個別リソースとしては出ない |
     | ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`（書き込み権限: `aws_iam_role_policy_attachment.chat_lambda_basic`） |

     # 試算金額
     前提：
          ・1か月の質問数を仮定します（利用者 300 人 × 1 日 50 回 × 20 日 = 300,000 回）
          ・入力トークンを10、出力トークンを90に変更した場合を計算
          　（テスト時は"inputTokens": 2, "outputTokens": 32, "totalTokens": 34を前提とし会話数を加味し増加）
     
     同じ単価と月30万回の前提で再計算すると、推論料金は月約 $6.66 USDです。
          入力：300,000 × 10 × $0.06 ÷ 1,000,000 = $0.18
          出力：300,000 × 90 × $0.24 ÷ 1,000,000 = $6.48
          合計：$6.66／月

          | サービス	| 概算	| 月額 |
          | Bedrock	| 入力10・出力90トークン、30万回	| $6.66 |
          | Lambda	| 30万回、128MB、平均4秒	| $2.56 |
          | API Gateway（REST）	| 30万回: $1.05 ＋ 約0.56GBの応答転送: 約$0.05	| $1.10 |
          | CloudFront	| 約6.6GB転送: 約$0.56 ＋ 約24,000リクエスト: 約$0.02	| $0.58 |
          | S3	| 約13,200 GET と約1.1MB保存	| 約$0.01未満 |
          | CloudWatch Logs	| 約1.2GB取り込み: $0.60 ＋保持分: 約$0.01	| $0.61 |
          | 合計	|	| 約$11.51/月 |

- AI ツールを使った箇所と、自分で確かめた範囲：
     AIツールでは、「役割表と構成」の情報と`terraform state list`とのマッピングや前提条件を変更した際の月額表算出。
     自分での確認は、金額の再計算を実施し、および前提条件の設定を実施。

- 気づき・疑問：
     AIエージェントをクラウド環境で利用する場合のコスト算出がBedrock以外にも考慮事項が多く、また利用モデルにより大きくコストが変わってくるため、注意が必要である。
     最近のLLM利用料金に関しては、各社トークンあたりの利用金額単価を上げてきており、クラウドで利用するメリットがある一方、今後、さらなる値上げなど考えるとローカルLLMを利用する環境構築なども視野にいえた方が良いと考える。クラウド環境利用によるインフラ基盤構築スキルの抽象化は、クラウド利用推進が本当に良いのかは、疑問として残る点がある。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルの変更 Nova Lite -> Nova MIcro.
- plan の差分（最後の行と、変わるリソース）：
     # 最後の行
     ## 変更前
          api_gateway_url = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/"
          aws_account_id = "230372368594"
          aws_region = "us-east-1"
          chat_api_endpoint = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/chat"
          chat_lambda_function_name = "simplechat-chat"
          cloudfront_distribution_id = "EQS39XDYHPLP1"
          cloudfront_url = "https://d2f7wy1r9bfm6f.cloudfront.net"
          model_id = "us.amazon.nova-lite-v1:0"
          user_pool_client_id = "1aaolorkblrgr85c55vcdfukp5"
          user_pool_id = "us-east-1_ygQRUwttx"
          website_bucket_name = "simplechat-web-baac4bd38fd9acf652287d97d7"

     ## 変更後
          api_gateway_url = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/"
          aws_account_id = "230372368594"
          aws_region = "us-east-1"
          chat_api_endpoint = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/chat"
          chat_lambda_function_name = "simplechat-chat"
          cloudfront_distribution_id = "EQS39XDYHPLP1"
          cloudfront_url = "https://d2f7wy1r9bfm6f.cloudfront.net"
          model_id = "us.amazon.nova-micro-v1:0"
          user_pool_client_id = "1aaolorkblrgr85c55vcdfukp5"
          user_pool_id = "us-east-1_ygQRUwttx"
          website_bucket_name = "simplechat-web-baac4bd38fd9acf652287d97d7"

     # 変わるリソース
          model_id = "us.amazon.nova-lite-v1:0"
          model_id = "us.amazon.nova-micro-v1:0"

- 変更の前後の結果（同じ質問での違い）：
     数値の比較
     | 指標	|Nova Lite（3回）	|Nova Micro（3回）	|見える差|
     |入力トークン平均	|19	|19	|同じ|
     |出力トークン平均	|約300	|295	|ほぼ同じ（約1.6%減）|
     |Duration 平均	|約3.68秒	|約3.12秒	|Micro が約15%短い|
     |初回を除いた Duration 平均	|約2.29秒	|約1.50秒	|Micro が約35%短い|
     |最大メモリ使用量	|92 MB	|92 MB	|同じ|
     |終了状態	|すべて end_turn	|すべて end_turn	|エラーなし|

     # 質問：コメダ珈琲店のおすすめメニューを3つ教えて
     # 変更前（詳細）
          026-12-06T08:12:17.890000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 Using model: us.amazon.nova-lite-v1:0
          2026-12-06T08:12:22.592000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 Bedrock response: {"output": {"message": {"content": [{"text": "コメダ珈琲店は、おいしいコーヒーと心地よい雰囲気で人気のあるカフェチェーンです。ここでは、コメダ珈琲店のおすすめメニューを3つ紹介します。\n\n1. **シロノワール**  \n   バニラアイスクリームにメープルシロップをかけて、生地に挟んだデザートです。外はサクッと中は もちもちの食感で、甘さ控えめのメープルシロップがバニラアイスとよく合います。\n\n2. **コメダのコーヒー （ブレンドコーヒー）**  \n   コメダ珈琲店のブレンドコーヒーは、深煎りの香ばしさとコクが特徴です。オリ ジナルブレンドの他、豆の産地によって異なる味わいのコーヒーも楽しめます。\n\n3. **モーニングセット**  \n   モーニングセットは、コーヒーや紅茶に様々なサイドメニューが付いてくるセットメニューです。例えば、「シロノワールセット」や「玉子サンドセット」など、組み合わせは豊富で、どれを選んでもコスパが高く、満足感があります。\n\nこれらのメニューは定番人気で、コメダ珈琲店の味を楽しむのにぴったりです。ぜひ、お試しください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 307, "totalTokens": 326, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          2026-12-06T08:12:22.610000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 REPORT RequestId: 2fa73e46-474a-43ca-a254-215c4070d2de  Duration: 6459.09 ms    Billed Duration: 6807 ms        Memory Size: 128 MB   Max Memory Used: 92 MB  Init Duration: 347.67 ms

          2026-12-06T08:12:54.446000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 Using model: us.amazon.nova-lite-v1:0
          2026-12-06T08:12:56.537000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 Bedrock response: {"output": {"message": {"content": [{"text": "コメダ珈琲店は、モーニングメニューやコーヒー、スイーツが豊富で、多くのファンに愛されています。以下に、コメダ珈琲店のおすすめメニューを3つ紹介します。\n\n1.  **シロノワール**\n    シロノワールは、コメダ珈琲店の看板スイーツのひとつです。自家製のバニラアイスと 、サクサクとしたクロワッサン生地が特徴です。甘さ控えめで、さっぱりとした味わいが楽しめます。\n2.  **モーニングセット**\n    コメダ珈琲店のモーニングセットは、コーヒーやジュースと、トーストやサンドイッチ、パンケーキなどがセットになったメニューです。特に、**エッグスフレトースト**や**モーニングドリンクセット**は人気があります。\n3.  **コメダ珈琲**\n    コメダ珈琲店のコーヒーは、ブレンドコーヒーから、アメリカンコーヒー、カフェラテ、カフェモカなど、幅広い種類が揃っています。特に、ブレンドコーヒーは、深いコクと香りが特徴で、多くの人に愛されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 284, "totalTokens": 303, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          2026-12-06T08:12:56.550000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 REPORT RequestId: a0295df1-9205-4ab8-9068-020d2041a561  Duration: 2103.77 ms    Billed Duration: 2104 ms        Memory Size: 128 MB   Max Memory Used: 92 MB


          2026-12-06T08:13:18.078000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 Using model: us.amazon.nova-lite-v1:0
          2026-12-06T08:13:20.551000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 Bedrock response: {"output": {"message": {"content": [{"text": "コメダ珈琲店は、モーニングメニューやコーヒー、スイーツなど幅広いメニューが人気です。以下におすすめメニューを3つ紹介します。\n\n1. **シロノワール**\n   - コ メダ珈琲の看板メニューの一つ。ふわふわのパンケーキにバニラアイスとコクのあるコーヒーシロップがたっぷりしみ込んでいます。甘すぎず、パンケーキの食感とコーヒーシロップのバランスが絶妙です。\n\n2. **モーニン グセット（例：エッグ＆ベーコン、エッグ＆ハム）**\n   - コメダのモーニングセットは、ドリンク（コーヒー 、カフェオレ、紅茶など）と選択できるメイン（エッグ＆ベーコン、エッグ＆ハムなど）がセットになっています。どれもボリュームがあり、バランスの良い朝食が楽しめます。\n\n3. **ドリップコーヒー**\n   - コメダのドリップコーヒーは、深い味わいと香りが特徴です。ブレンドコーヒーやシングルオリジンコーヒーなど、好みに合わせて選べます。シンプルながらも味わい深いコーヒーを楽しみたい方におすすめです。\n\nこれらのメニューは定番の人気メニューですが、季節限定メニューなどもあるので、店舗に足を運んで新たな発見も楽しむことができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 308, "totalTokens": 327, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          2026-12-06T08:13:20.553000+00:00 2026/12/06/[$LATEST]b94ed1e1137443ba854c3b873554e192 REPORT RequestId: b2f1ef45-6420-487e-80a3-fbd4fb33defb  Duration: 2475.74 ms    Billed Duration: 2476 ms        Memory Size: 128 MB   Max Memory Used: 92 MB

     # 変更後（詳細）
          aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'


          2026-12-06T08:24:15.227000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 Using model: us.amazon.nova-micro-v1:0
          2026-12-06T08:24:19.839000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 Bedrock response: {"output": {"message": {"content": [{"text": "コメダ珈琲店は、人気のあるコーヒー店の一つで、様々なメニューが用意されています。以下は、その中からおすすめの3つのメニューです。\n\n1. **シロチョコ**:\n   コメダの看板メニューの一つで、シロチョコはチョコレートシロップと生クリームを混ぜた特製ドリンクです。甘くて濃厚な味わいが特徴で、多くの人に愛されています。\n\n2. **コメダ珈琲**:\n   コメダ珈琲店のコーヒーは 、店内の雰囲気と共に有名です。深煎りのコクがあり、珈琲好きにはたまらない味わいです。シロチョコとの相性も抜群です。\n\n3. **ハードボイルドエッグ**:\n   こちらは、シロチョコやコーヒーと一緒に食べることが多 いメニューです。卵をしっかりとゆでたものに、塩コショウで味付けされています。シンプルながら、コメダのメニューに合う一品です。\n\nこれらのメニューは、コメダ珈琲店の代表的な人気メニューです。ぜひ一度試してみてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 267, "totalTokens": 286, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          2026-12-06T08:24:19.841000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 REPORT RequestId: 3da914bf-679f-4493-ac37-70007a7d0c46  Duration: 6366.29 ms    Billed Duration: 6694 ms        Memory Size: 128 MB   Max Memory Used: 92 MB  Init Duration: 326.75 ms


          2026-12-06T08:24:33.378000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 Using model: us.amazon.nova-micro-v1:0
          2026-12-06T08:24:34.847000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 Bedrock response: {"output": {"message": {"content": [{"text": "コメダ珈琲店は、豊かなメニューと温かいサービスで人気のカフェです。以下に、特におすすめのメニューを3つ紹介します。\n\n1. **シロノヴァン**:\n   コメダ珈琲店の看板メニューの一つで、クリームとソースがたっぷり入ったパンケーキです。ふわふわの生地にキャラメルソースとバニラアイスがトッピングされ、甘さと濃厚なクリームの相性は抜群です。\n\n2. **珈琲屋さんのカフェラテ**:\n   コメダのコーヒーは、その豊かな香りと深いコクが特徴です。カフェラテは、コメダのコーヒーとミルク が絶妙なバランスでブレンドされ、甘さ控えめで飲みやすいのが魅力です。\n\n3. **モーニングセット**:\n    コメダのモーニングセットは、シンプルながらもバランスの良いメニューが人気です。特に「ベーコンエッグとフレンチトーストセット」は、トーストにジューシーなベーコンエッグがのった、心温まる一品です。\n\nこれらのメニューは、コメダ珈琲店の雰囲気と味を十分に楽しむことができる代表的な選択肢です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 302, "totalTokens": 321, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          2026-12-06T08:24:34.867000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 REPORT RequestId: 06123139-0a3e-4443-b21f-8f0c0a758aae  Duration: 1489.94 ms    Billed Duration: 1490 ms        Memory Size: 128 MB   Max Memory Used: 92 MB


          2026-12-06T08:24:52.344000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 Using model: us.amazon.nova-micro-v1:0
          2026-12-06T08:24:53.842000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 Bedrock response: {"output": {"message": {"content": [{"text": "コメダ珈琲店は、人気の喫茶店の一つで、メニューが豊富で個性的です。おすすめメニューを3つ紹介します。\n\n1. **シロノワール**:\n   シロノワールは、コメダ珈琲店の看板商品の一つです。生地はサクサクで、中にはカスタードクリームがたっぷり入っています。バニラアイスクリームが添えられており、さらに甘さが増して美味しさが倍増します。\n\n2. **珈琲**:\n   コメダ珈琲店の珈 琲は、店内では「コメダ珈琲」として知られています。自家焙煎のコーヒー豆を使用しており、独特の香りと深い味わいが特徴です。ブラックで飲むのが定番ですが、ミルクやシロップを加えてカスタマイズするのもおすすめです。\n\n3. **いちご大福**:\n   こちらも人気メニューの一つです。中身はもちもちの餅に、甘い粒あんが詰め られています。上にはコメダ珈琲店の特徴的なパッケージに合わせた飾り付けが施されています。\n\nこれらのメニューは、コメダ珈琲店の雰囲気と味を楽しむのにぴったりです！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 316, "totalTokens": 335, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
          2026-12-06T08:24:53.844000+00:00 2026/12/06/[$LATEST]2770a92566f649b692a0548938adaa70 REPORT RequestId: 948ed206-5566-46d6-bc68-32b91c1d51f5  Duration: 1500.63 ms    Billed Duration: 1501 ms        Memory Size: 128 MB   Max Memory Used: 92 MB
      
- 戻し方と、戻した結果：
     # 戻し方：　
     traform.tfvarsファイル内　model_idの変更とその後のファイル反映
     最新のstateの再作成

          terraform plan -out=day7-replanned.tfplan
          terraform show -no-color day7-replanned.tfplan
          terraform apply day7-replanned.tfplan

     # 戻した結果：
     無事、モデルの変更が可能（Changeとして記録）

          terraform apply day7-replanned.tfplan
          aws_lambda_function.chat: Modifying... [id=simplechat-chat]
          aws_lambda_function.chat: Modifications complete after 8s [id=simplechat-chat]
          Releasing state lock. This may take a few moments...

          Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

          Outputs:

          api_gateway_url = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/"
          aws_account_id = "230372368594"
          aws_region = "us-east-1"
          chat_api_endpoint = "https://fk2r9yxmwi.execute-api.us-east-1.amazonaws.com/prod/chat"
          chat_lambda_function_name = "simplechat-chat"
          cloudfront_distribution_id = "EQS39XDYHPLP1"
          cloudfront_url = "https://d2f7wy1r9bfm6f.cloudfront.net"
          model_id = "us.amazon.nova-lite-v1:0"
          user_pool_client_id = "1aaolorkblrgr85c55vcdfukp5"
          user_pool_id = "us-east-1_ygQRUwttx"
          website_bucket_name = "simplechat-web-baac4bd38fd9acf652287d97d7"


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
- `terraform destroy` の最後の行：
     Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
     バケット simplechat-tfstate-xxxxxxxxxxxxx-us-east-1 を削除しました。
