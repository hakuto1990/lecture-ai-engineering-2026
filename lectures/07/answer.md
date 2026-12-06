# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：未記録（デプロイ後の動作確認は実施済み）
- STEP 4 の `cloudfront_distribution_id`：`E3UP650B2Q674M`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T03:10:03.669000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:10:04.649000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be Bedrock response: {"output": {"message": {"content": [{"text": "昔々、年配の夫婦が、小さな桃から赤ん坊の男の子が生まれた話です。\nその男の子は強くて、鬼退治を手伝う話です。\n最後には、鬼たちが桃太郎の農場を手伝うようになった話です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 63, "totalTokens": 75, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:10:04.669000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be REPORT RequestId: 06707c4e-e81b-42ea-9de9-a2e30bc0126f    Duration: 2808.76 ms    Billed Duration: 3168 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 359.17 ms
2026-12-06T03:10:12.658000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:10:14.231000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be Bedrock response: {"output": {"message": {"content": [{"text": "私の名前はOpen Assistantです。私はオープンソースのチャットボットであり、オープンな人工知能アシスタントプロジェクトです。私たちの目標は、人々が人工知能の力を利用できるようにし、あらゆる種類の質問に対して正確で信頼できる回答を提供することです。私たちのコミュニティは、言語モデルの精度を向上させ、ますます洗練された人工知能アシスタントを作成するために一生懸命働いています。オープンアシスタントは、オープンで透明性が高く、公平性と包括性に重点を置いた人工知能アシスタントを作ることを目指しています。私たちは、人工知能が社会にとって有益であり、すべての人にとってアクセス可能であることを信じています。私たちの使命は、オープンな人工知能アシスタントを作成し、人々がその力を理解し、探求し、活用できるようにすることです。私たちのプロジェクトは、オープンソースコミュニティとオープンに協力し、人工知能の未来を形作るのを助けてくれる人々からの貢献を歓迎します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 81, "outputTokens": 255, "totalTokens": 336, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:10:14.250000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be REPORT RequestId: 4e0fd6da-2412-4414-a16c-0f88e062f4e1    Duration: 1591.69 ms    Billed Duration: 1592 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T03:10:23.014000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:10:24.759000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、モデルに関する具体的な情報はオープンアシスタントプロジェクトの範囲外です。オープンアシスタントはオープンソースのプロジェクトであり、オープンな人工知能アシスタントを作成するためのモデルを開発し、共有することを目的としています。オープンアシスタントのコミュニティは、オープンで透明性が高く、公平性と包括性に重点を置いた人工知能アシスタントを作成することを目指しています。オープンアシスタントは、オープンなデータセットとアルゴリズムを使用して開発され、オープンソースコミュニティによって継続的に改善されています。オープンアシスタントの使命は、オープンな人工知能アシスタントを作成し、人々がその力を理解し、探求し、活用できるようにすることです。オープンアシスタントのコミュニティは、オープンソースの開発者や研究者からの貢献を歓迎し、人工知能の未来を形作るのを助けてくれる人々からの貢献を歓迎しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 344, "outputTokens": 256, "totalTokens": 600, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:10:24.770000+00:00 2026/12/06/[$LATEST]ef1c7acbeef94e96a1f2fdada989a0be REPORT RequestId: 3ab8afa5-8a55-4193-bfe1-d0c766effba0    Duration: 1756.49 ms    Billed Duration: 1757 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：Terraformを用いることで複数のAWSサービスをまとめて構築でき、planで変更内容を事前に確認できることを理解した。また、S3の用途の違いや、会話履歴による入力トークン数の増加、初回のコールドスタートについても理解できた。

## 宿題

- どこまで進んだか：発展1
- やったこと：AWSへの初回デプロイ、認証・ログの確認、月額費用の試算、Nova Microへの変更と復元、Gemini APIへの接続変更を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：2026年12月6日12:10頃（JST）、Nova Liteで3回の回答生成を確認した。入力トークン数は12、81、344、出力トークン数は63、255、256、Lambdaの実行時間は2808.76、1591.69、1756.49msだった。
  - 公開範囲：CloudFrontの画面はURLを知っていれば開けるが、チャット機能の利用にはCognitoによる認証が必要。登録したメールアドレスのみログイン可能で、自己登録は不可。未認証でAPIを呼ぶと401が返ることを確認した。
  - 構成：CloudFrontが画面を配信し、S3が画面ファイルを保存する。Cognitoが認証、API GatewayがAPIの受付と認証確認、Lambdaがバックエンド処理、Bedrockが回答生成、CloudWatch Logsがログ管理を担う。別のS3バケットでTerraformのstateを管理する。
  - 月額試算：100人×1日10回×20日＝20,000回/月と仮定。Nova Liteの実測3回の平均は入力145.67、出力191.33トークン。100万トークンあたり入力0.06ドル、出力0.24ドルとすると、20,000×(145.67×0.06＋191.33×0.24)÷1,000,000＝約1.09ドル/月となる。無料利用枠適用前の推論費用のみで、他のAWSサービスの費用は含まない。少数の実測値に基づく概算。参照：https://aws.amazon.com/bedrock/pricing/ 、https://modelavailability.com/models/amazon/nova-lite （米国クロスリージョン推論の単価の参考）
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを使ってサービスの役割の理解、コードの修正案、エラー原因の調査、費用試算、記録の整理を行った。自分でAWSへのログイン、planの確認、コードの編集、apply、画面からの質問、CloudWatch Logsの確認を行った。
- 気づき・疑問：フロントエンドを変更せずにLLMの接続先を変えられることから、機能を分離するメリットを理解した。また、モデルによって回答の正確性が異なり、アプリの正常動作と回答品質は分けて評価する必要があると感じた。

### 実装 の記録

- 変更したところと理由：`terraform.tfvars`の`model_id`を`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`に変更し、回答内容や実行時間の違いを比較した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat`の環境変数`MODEL_ID`のみが更新された。
- 変更の前後の結果（同じ質問での違い）：桃太郎の話を3行で説明する質問に対し、Liteは入力12、出力63トークン、実行時間2808.76ms、Microは入力12、出力115トークン、実行時間2820.22msだった。どちらも物語に事実と異なる内容が含まれたが、Microは犬・猿・キジを登場させた。2回目の実行時間はLiteが1591.69ms、Microが866.15msだった。ただし、出力長等が異なるため性能差とは断定できない。
- 戻し方と、戻した結果：`terraform.tfvars`の`model_id`をNova Liteに戻し、planとapplyを実行した。`terraform output model_id`で`us.amazon.nova-lite-v1:0`に戻ったことを確認した。

### 発展1 の記録

- 接続先と、使ったモデル：Google Gemini API、`gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：HTTPS POSTの`generateContent`を利用し、`x-goog-api-key`で認証する。Bedrockの`messages`をGeminiの`contents`に、`assistant`を`model`に、`content`を`parts`に変換した。生成設定は`generationConfig`を使用し、回答本文を`candidates[0].content.parts`、トークン情報を`usageMetadata`から取得した。フロントエンドへのレスポンス形式は変更していない。
- API キーの渡し方：Codespacesの環境変数からAWS CLIでSecrets Managerに登録し、TerraformではシークレットのARNのみを参照する。Lambdaの実行ロールには対象シークレットに限定した`secretsmanager:GetSecretValue`を付与し、初回取得後にグローバル変数で再利用する。既存のBedrock権限は復元を容易にするため残した。
- 観測した失敗と、その原因・修正の根拠：Lambdaへのデプロイ後、画面でHTTP 500が発生した。CloudWatch Logsで`name 'messages' is not defined`を確認し、会話履歴の変数が未定義のまま参照されていたことが原因だと分かった。`lambda_handler`内でリクエストを解析し、会話履歴とユーザーの発言を格納してからGemini APIを呼び出すように修正し、再デプロイした。修正後は3回連続で正常応答を確認した。
- 動作の結果（Lambda のログなど）：初回のplanは`Plan: 1 to add, 1 to change, 0 to destroy.`で、IAMポリシーの追加とLambdaの変更を確認した。修正後のログではモデル名が`gemini-3.5-flash-lite`、終了理由が3回とも`STOP`だった。入力トークン数は12、89、108、出力は69、9、46、実行時間は3176.48、507.23、706.09msだった。桃太郎の質問にはきびだんごや鬼ヶ島を含む概ね正確な3行の回答が返り、モデルについてもGoogle製のGeminiと回答した。

```text
2026-12-06T03:51:03.088000+00:00 Error: name 'messages' is not defined
2026-12-06T03:55:15.027000+00:00 Using model: gemini-3.5-flash-lite
2026-12-06T03:55:18.183000+00:00 Gemini response: {"modelVersion": "gemini-3.5-flash-lite", "finishReason": "STOP", "usageMetadata": {"promptTokenCount": 12, "candidatesTokenCount": 69, "totalTokenCount": 81, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 12}], "serviceTier": "standard"}}
2026-12-06T03:55:18.203000+00:00 REPORT RequestId: 7e8947fc-dd7f-48e8-83c4-f0046253ac2c    Duration: 3176.48 ms    Billed Duration: 3514 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 336.87 ms
```

（発展1のログは必要箇所を抜粋し、ログストリーム名を省略した。）

画面での回答例：

> 桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事に鬼を退治しました。
>
> 道中で出会ったお供にきびだんごをあげて団結し、宝物を持って村へ元気に帰還しました。
>
> めでたしめでたし。

「あなたはなんというモデルですか？」には「私はGoogleが開発したAIモデルです。」と回答し、続く発言にもGeminiであると回答した。モデル名は自己申告だけでなくLambdaのログとAPIレスポンスの`modelVersion`で確認した。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：発展2には進まないため未実施。

### 発展2 の記録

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

- 片付けの状況：済
- terraform destroy の最後の行：
  Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除：
  Versions: 21 件を削除しました。
  DeleteMarkers: 12 件を削除しました。
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- Secrets Manager：
  simplechat/gemini-api-key を削除した。
  describe-secret を実行し、ResourceNotFoundException
  が返ることを確認した。