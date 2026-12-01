# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
- STEP 4 の `cloudfront_distribution_id`：E347KR6GDGBM6F

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T06:53:50.831000+00:00 2026/12/01/[$LATEST]9213751d12884d39bdb1ac07b6691458 Using model: us.amazon.nova-lite-v1:0
2026-12-01T06:53:51.435000+00:00 2026/12/01/[$LATEST]9213751d12884d39bdb1ac07b6691458 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 24, "totalTokens": 26, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T06:53:51.450000+00:00 2026/12/01/[$LATEST]9213751d12884d39bdb1ac07b6691458 REPORT RequestId: 817e77fd-308f-47d8-bc4c-16d8ee9e984b   Duration: 2289.06 ms    Billed Duration: 2615 ms        Memory Size: 128 MB     Max Memory Used: 90 MB Init Duration: 325.94 ms
```

- 気づき・疑問：
  - 401 は API Gateway が Cognito のトークンを確かめて返しており、Lambda は呼ばれないため、Lambda のログにも出ない。認証の失敗を調べるときは API Gateway 側を見る必要がある。
  - アカウントの Bedrock が使えたため、共有 Bedrock への切り替え（Switching のログ）は発生しなかった。
  - 初回リクエストだけ Init Duration が 326 ms あった（コールドスタート）。2回目以降は REPORT に出ていない。
  - plan で想定外の destroy や replace がなく、「36 to add」で apply が 36 件の作成と一致した。保存した plan を apply に渡すと、plan で読んだ内容だけが適用される点が安心だった。
  - 疑問：Lambda のメモリが 128 MB で、実使用が 90 MB だった。上限に近いが、長い会話や大きな応答でも収まるのか。
  - 疑問：CloudFront の URL は誰にでも見えるが、画面だけを見せることに問題はないのか（API は認証で守られている）。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習 STEP 1〜5 を完了し、基礎の4項目を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Lambda のログで3回の質問を確認した。使ったモデルは us.amazon.nova-lite-v1:0。トークン数は (入力2, 出力24)、(42, 512)、(571, 297)。実行時間は 2,289 ms、2,792 ms、1,719 ms で、メモリは 128 MB 中 90 MB を使った。2回目は stopReason が max_tokens で、回答が途中で切れた。共有 Bedrock への切り替えは出ず、自分のアカウントの Bedrock で動いた。
  - 公開範囲：画面（CloudFront）の URL を知っていれば画面は表示できるが、チャットの API は Cognito のトークンがないと 401 で拒否される。サインアップはできず、allowed_emails のアドレスだけがログインできる。
  - 構成：CloudFront（aws_cloudfront_distribution.website）と S3（aws_s3_bucket.website）が画面の配信と保存、Cognito（aws_cognito_user_pool.chatbot）が認証、API Gateway（aws_api_gateway_rest_api.chatbot）が API の入口、Lambda（aws_lambda_function.chat）がアプリの処理、Bedrock（Nova Lite）が回答の生成、CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）がログを担う。
  - 月額試算：月 20,000 回（100人×1日10回×20日）を仮定。3回のログの平均は入力約205、出力約278トークン。Nova Lite の単価は入力 0.06 ドル、出力 0.24 ドル（100万トークンあたり）で、推論の月額は約 1.58 ドル。保守側（入力571、出力512）では約 3.14 ドル。他サービスは含まない。サンプルは3件のみで目安。
- AI ツールを使った箇所と、自分で確かめた範囲：（実際に使った内容を書いてください）
- 気づき・疑問：maxTokens が 512 のため長い回答が途中で切れた。401 は API Gateway が返し、Lambda のログには出ない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.py の inferenceConfig.maxTokens を 512 から 1024 に変更した。基礎の確認で、長い質問（一週間の筋トレ計画）の回答が stopReason: max_tokens で途中で切れたため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：Plan: 0 to add, 1 to change, 0 to destroy.
  - 変わるリソース：aws_lambda_function.chat（update in-place）。source_code_hash が "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" から "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg=" に更新。ほかのリソースの変更・削除・置換はない。
- 変更の前後の結果（同じ質問での違い）：同じ質問「一週間の筋トレ計画」で比較。変更前（maxTokens 512）は stopReason が max_tokens で、木曜日の途中で回答が切れた（入力42、出力512、2,792 ms）。変更後（maxTokens 1024）は stopReason が end_turn で、日曜日と締めの注意書きまで完了した（入力884、出力1,021、9,939 ms）。入力は前の会話の履歴を含むため、条件は完全には同一でない。出力は上限の直前で、さらに長い質問では再び切れる可能性がある。出力が約2倍、実行時間が約3.6倍になった。いずれも Lambda の timeout 30 秒、API Gateway の 29 秒の上限内に収まった。
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で index.py を戻し、terraform plan で source_code_hash が "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg=" から元の "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" に戻ること、Plan: 0 to add, 1 to change, 0 to destroy. で aws_lambda_function.chat だけが更新されることを確認してから apply した（Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）。戻した後に同じ質問を送ると、stopReason が max_tokens、出力が 512 トークンに戻り、木曜日の途中で回答が切れた。入力トークンは会話の履歴が積み上がって 2,200 になっていた（機能の変更ではなく会話が続いたため）。

- 気づき・疑問：maxTokens を上げると出力が約2倍、実行時間が約3.6倍になった（出力トークン数にほぼ比例して時間と費用が増える）。会話を続けると、前の回答も入力に含まれるため、入力トークンが 42 → 884 → 2,200 と積み上がる。月額試算は会話の長さに強く依存し、履歴の扱い（件数の上限や要約）が費用に効くはずだ。疑問：出力が上限の直前（1,021/1,024）だったが、上限を超える長さの要求にはどう対処するのが妥当か。
- 2-1 の後始末：lambda_alias.tf を削除し、api_gateway.tf・lambda.tf・outputs.tf・variables.tf を git restore で戻し、terraform.tfvars から stable_version と canary_weight の行を消して model_id を nova-lite に戻した。plan は Plan: 2 to add, 3 to change, 3 to destroy.（エイリアスの削除、許可とデプロイの置き換え、関数の publish と MODEL_ID の更新など）で、apply は 24.772 秒。その後の plan は No changes.、$LATEST を直接呼んだ結果は FunctionError なしで、ログは Using model: us.amazon.nova-lite-v1:0・stopReason end_turn だった。ブラウザからも回答が返った。
- バージョンは Terraform の管理外のため、版 1 と版 2 は、エイリアスを消したあとも AWS に残る（関数を削除する片付けのときに消える）。
- 同じ plan ファイルで terraform apply を 2 回実行すると、2 回目は Saved plan is stale で止まった（1 回目の apply で state が変わるため。止まるのが正しい動き）。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->
- 接続先と、使ったモデル：Gemini API（generativelanguage.googleapis.com/v1beta）、モデルは gemini-3.5-flash-lite。
- API の仕様（認証・リクエストとレスポンスの形）：認証はヘッダー x-goog-api-key。リクエストは contents（役割は user / model）の中に parts[].text を置く形。レスポンスは candidates[0].content.parts[].text に本文、finishReason に終了理由（STOP）、usageMetadata にトークン数（promptTokenCount 9、candidatesTokenCount 79、totalTokenCount 88）が入る。Bedrock の messages / assistant / content / usage とは項目名と構造が異なる。parts には thoughtSignature も入り得るため、本文は text を持つ要素を連結して取り出す。

- API キーの渡し方：Terraform を通さず、AWS CLI で Secrets Manager にシークレット（simplechat/gemini-api-key）として保存した。Terraform では data "aws_secretsmanager_secret" で名前から ARN だけを読み、Lambda の環境変数 GEMINI_SECRET_ARN に ARN を渡し、実行ロールに secretsmanager:GetSecretValue（対象はそのシークレット1件）を付けた。Lambda は実行時に get_secret_value でキーを読み、グローバル変数に保持して毎回は読まない。キーはコード、Git、環境変数、state に入らない。plan の差分は「Plan: 0 to add, 2 to change, 0 to destroy.」で、変わるのは aws_iam_role_policy.chat_lambda_bedrock（GetSecretValue の追加）と aws_lambda_function.chat（source_code_hash、MODEL_ID を gemini-3.5-flash-lite に、GEMINI_SECRET_ARN の追加）の2つ。

- 動作の結果（Lambda のログなど）：apply 後（Apply complete! Resources: 0 added, 2 changed, 0 destroyed.）、画面から質問して回答が返った。ログの Using model: は gemini-3.5-flash-lite、finishReason は STOP。1回目は入力2,727・出力99トークン、Duration 3,541 ms（Init 345 ms）、2回目は入力2,833・出力26トークン、Duration 518 ms。入力が大きいのは、画面の会話が前の履歴の続きだったため。1回目が遅いのは、起動と Secrets Manager からのキー取得、外部 API への初回接続が加わるためと考えられる。メモリは 92 MB（Bedrock のときは 90 MB）。応答の parts に thoughtSignature が入るため、本文は text を持つ要素を連結して取り出している。

- 観測した失敗と、その原因・修正の根拠：実運用（Lambda 経由）では失敗は出なかった。そこで、Codespaces から curl で Gemini API に直接、3種類を再現した（Lambda 経由ではない）。
  1) 認証：誤ったキーで HTTP 400（status INVALID_ARGUMENT、details.reason が API_KEY_INVALID）。401/403 ではなく 400 で返るため、ステータスだけでなく details.reason を見て切り分ける必要がある。原因はキーの誤り。実装ではキーを Secrets Manager から読むので、失敗時は保存した値と GEMINI_SECRET_ARN の指す先を確認する。
  2) 接続：存在しないモデル名で HTTP 404（NOT_FOUND、メッセージにモデル名と v1beta・generateContent の記載）。原因は MODEL_ID の誤り。MODEL_ID が URL の一部になるため、terraform.tfvars の値を確認する。
  3) 入力：役割を Bedrock の assistant のまま送ると、予想に反して HTTP 200 で成功した（この条件：v1beta、gemini-3.5-flash-lite）。このため役割変換（assistant → model）は必須ではなかったが、公式仕様（user / model）に合わせて変換を残した。ほかのモデルや将来の版で拒否される可能性は未確認。
  未確認：429（利用上限）、timeout、5xx。Lambda の timeout は 30 秒、API Gateway の上限は 29 秒で、実装の HTTP 呼び出しの timeout は 25 秒にしている。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：git restore で index.py と lambda.tf を戻し、terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に書き直した。plan の最後の行は「Plan: 0 to add, 2 to change, 0 to destroy.」。変わるのは aws_iam_role_policy.chat_lambda_bedrock（GetSecretValue の削除）と aws_lambda_function.chat（MODEL_ID を gemini-3.5-flash-lite から us.amazon.nova-lite-v1:0 に、GEMINI_SECRET_ARN の削除、source_code_hash を 97za2F2J... に戻す）。apply（Apply complete! Resources: 0 added, 2 changed, 0 destroyed.）後、ログの Using model: は us.amazon.nova-lite-v1:0 で、Bedrock response: も出た。入力3,209トークンは会話履歴の積み上がりによる。Secrets Manager のシークレット（simplechat/gemini-api-key）は Terraform の管理外のため、片付けで削除する。


### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：カナリア（Green に 10%）で、次の3点をすべて満たしたら切り替える。1つでも外れたら切り戻す。(1) エラーが 0 件（ログに Error: がなく、HTTP 500 がない）。(2) 応答時間が Blue と同程度（REPORT の Duration が Blue の中央値の 2 倍以内。起動時の Init Duration がある呼び出しは除く）。(3) 回答が最後まで返っている（Bedrock response の stopReason が end_turn。max_tokens は不可）。Green の振り分けは 30 回の呼び出しで見て、Green の回数が少ないときは判断せず、回数を増やす。

- 2-1 Green の変更：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更した（コードは変えていない。Blue と Green の差はモデルだけ）。同じ apply で stable_version = "1"（Blue を固定）と canary_weight = 0.1 を追加した。stable_version が null のままだと、live が最新版に追従して Green が 100% になるため。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.（aws_lambda_alias.live の追加、aws_lambda_permission.api_gateway と aws_api_gateway_deployment.chatbot の置き換え、aws_lambda_function.chat と aws_api_gateway_integration.chat_post と aws_api_gateway_stage.prod の更新。apply 後は最新の版が 1、live は版 1 を指し、RoutingConfig は null）。カナリア：Plan: 0 to add, 2 to change, 0 to destroy.（aws_lambda_function.chat の MODEL_ID の更新と、aws_lambda_alias.live への routing_config の追加。function_version は 1 のまま）。切り替え：Plan: 0 to add, 1 to change, 0 to destroy.（aws_lambda_alias.live の function_version を "1" から "2" に変更し、routing_config を削除。Lambda 関数は変更なし）。切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.（function_version を "2" から "1" に変更）。

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：live を計 90 回呼び出し（30 回 + 60 回）、ExecutedVersion は版 1（Blue、nova-lite）が 81 回、版 2（Green、nova-micro）が 9 回（約 10%）。FunctionError は全件 None、ログの Error: は 0 件。ブラウザ確認の 1 回を加えた版 1 の 82 件と、版 2 の 9 件は、すべて stopReason が end_turn。Duration は、版 1 が中央値約 620 ms、版 2 が中央値約 420 ms。版 2 のうち 2 件（2,455 ms と 2,496 ms）は Blue の中央値の 2 倍（約 1,240 ms）を超えたが、ログで Init Duration がある起動時の呼び出しだった。版 1 の外れ値（2,863 ms と 3,337 ms）も同じく起動時だった。起動時を除くと、版 1（80 件）が中央値約 612 ms・平均約 672 ms・最大 1,767 ms、版 2（7 件）が中央値約 402 ms・平均約 432 ms・最大 593 ms で、版 2 に基準を超えた呼び出しはなかった。Using model: は、版 1 が us.amazon.nova-lite-v1:0、版 2 が us.amazon.nova-micro-v1:0 で、振り分けが確認できた。

- 2-1 切り替えたか、切り戻したか、その理由：切り替えた（stable_version = "2"、canary_weight = 0）。判断の基準 3 点を満たしたため。(1) エラーは 0 件。(2) 起動時を除く Duration は、Green の中央値が約 402 ms で、Blue の約 612 ms の 2 倍以内。(3) stopReason は、Green の 9 件がすべて end_turn。注意点は、Green の標本が 9 件（起動時を除くと 7 件）と少ないこと。切り替えの apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed.（time の real は 11.953 秒）。get-alias は Version "2"・RoutingConfig null で、live の 10 回の呼び出しがすべて版 2 だった。その後、切り戻しの手順を確かめるために、stable_version = "1" で版 1 に戻した（版 2 に問題が見つかったわけではない）。

- 2-1 切り戻しにかかった時間：stable_version を "1" にして、plan が 16.674 秒、apply が 11.813 秒（time の real）。合計約 28.5 秒（コマンドの実行時間のみで、tfvars の書き換えや確認の時間は含まない）。apply 後は get-alias が Version "1"・RoutingConfig null で、live の 10 回の呼び出しがすべて版 1 だった。Lambda 関数は変更せず、エイリアスの向き先だけを変えたため、デプロイのやり直しは不要だった。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：aws lambda update-alias --function-version 2 で、live を手作業で版 2 にした（terraform.tfvars は stable_version = "1" のまま）。plan は、aws_lambda_alias.live の function_version が "2" -> "1" になる 1 件の更新で、Plan: 0 to add, 1 to change, 0 to destroy.（Terraform は、手作業の変更を元に戻そうとする）。Terraform にそろえて、terraform apply で版 1 に戻した（理由：手作業は確認のための一時的な変更で、tfvars の版 1 が正しい状態だったため。手作業を正とするなら、tfvars を stable_version = "2" に書き換えて、plan を No changes. にそろえる）。apply は Apply complete! Resources: 0 added, 1 changed, 0 destroyed.（time の real は 11.923 秒）で、続けて実行した terraform plan は No changes. になった。


- 2-2 使った AI と、指示（貼り付け）：VS Code の GitHub Copilot（エージェントモード。コマンド実行の前に確認が出る設定で、自動承認は使っていない）。指示は次のとおり。
```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

Green の変更：simplechat/lambda/index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない（起動時の Init Duration がある呼び出しは除く）、回答が途中で切れない（ログの stopReason が max_tokens でない）

次のルールを必ず守ってください。
- 次の 4 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  0. エイリアスを経由する構成にする terraform apply の前（plan の結果を報告する）
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```
（0 番は、問題文の例の 3 か所に、エイリアス化の apply でも止まるよう、自分で足したもの。エイリアス化と Green を同時に適用すると、stable_version が null の間、Green が 100% になるため。）

- 2-2 ① デプロイの報告と、自分の判断：（ゲート 0）Copilot の報告は、baseline の plan が No changes.、エイリアス構成の plan が Plan: 3 to add, 3 to change, 2 to destroy.（live エイリアスの追加、API Gateway の呼び出し先をエイリアス経由に変更、Lambda の publish の有効化、API Gateway のデプロイと Lambda の呼び出し許可の置き換え。Green の変更はまだ行っていない）。自分でも、git diff でコードを（2-1 と同じ内容、index.py と terraform.tfvars は未変更）、terraform show で計画ファイル（simplechat/terraform/.build/bluegreen-alias.tfplan）を確かめた。変わるのは 6 件だけで、MODEL_ID と source_code_hash は変わらず、S3・CloudFront・Cognito も含まれないことを確かめ、報告と一致したので承認した。承認のとき、版の番号は手順書の 1 ではなく、確かめた番号を使うよう添えた。承認後、Copilot が適用した（Apply complete! Resources: 3 added, 3 changed, 2 destroyed.）。chat_lambda_latest_version は 3（2-1 で作った版 1・2 が残っているため）、live の FunctionVersion は 3 で RoutingConfig は null、live を 5 回呼んで、すべて版 3 で FunctionError なしだった。（ゲート 1）Copilot の報告は、計画ファイル bluegreen-canary.tfplan、Plan: 0 to add, 2 to change, 0 to destroy.、変更リソースは aws_lambda_alias.live と aws_lambda_function.chat、エイリアスの function_version は "3" のまま、routing_config は Green の版に重み 0.1。変更は index.py の maxTokens を 512 から 16 にしたことと、terraform.tfvars に stable_version = "3" と canary_weight = 0.1 を追加したことだけ。自分でも、git diff と grep で、変更が報告どおりであることを確かめ（model_id は nova-lite のまま）、計画ファイル（.build/bluegreen-canary.tfplan）を terraform show で確かめた。function_version が変更の行に出ず、MODEL_ID も変わらないことを確かめたうえで承認した。

- 2-2 ② カナリアの状況の報告と、自分の判断：（ゲート 2）Green は版 4、live は版 3 を主に指し、版 4 への重みは 0.1。全 90 回の呼び出しは、版 3 が 82 回、版 4 が 8 回で、FunctionError はなく、ログの Error: も両版とも 0 件。最初の 30 回は自由形式の入力で、Blue も 26 回中 25 回が max_tokens になったため、回答完了の比較に使わず、短く答えられる入力にして追加 60 回を確認した。その 60 回は、Blue（版 3）が 56 回・stopReason は end_turn が 56 件、起動時を除く Duration は 55 件で中央値 567.40 ms・最大 797.73 ms。Green（版 4）は 4 回・stopReason は max_tokens が 4 件で、起動時を除く Duration は 3 件で中央値 442.07 ms・最大 448.95 ms。AI は、応答時間の基準は満たすが、回答が途中で切れない基準を満たさないため、版 3 への切り戻しを提案した。自分でも、aws lambda get-alias（live は版 3 を指し、版 4 に重み 0.1）と、ログの stopReason の版ごとの集計を確かめた。集計は、版 3 が end_turn 62 件・max_tokens 25 件（max_tokens は、最初の自由形式の 30 回の入力ぶん）、版 4 が max_tokens 8 件のみ（end_turn は 0 件）で、報告と一致した。Green の標本は少ないが、観測した全件が基準（回答が途中で切れない）に違反しているため、切り戻しを承認した。

- 2-2 ③ 切り替えの報告と、自分の判断：（ゲート 3）カナリアの判断が切り戻しだったため、切り替えではなく切り戻しの plan を作らせた。Copilot の報告は、計画ファイル bluegreen-rollback.tfplan、Plan: 0 to add, 1 to change, 0 to destroy.、変更リソースは aws_lambda_alias.live のみ、function_version は変更前後とも "3"、routing_config（版 4 への重み 0.1）は削除。変更は terraform.tfvars の canary_weight を 0 にした 1 か所だけで、stable_version = "3" は維持し、index.py を含む他のファイルは変更していない。自分でも、計画ファイル（.build/bluegreen-rollback.tfplan）を terraform show で確かめ、tfvars（model_id は nova-lite、stable_version = "3"、canary_weight = 0）と、index.py の変更が maxTokens の 1 行のままであることを確認して承認した。適用の結果は Apply complete! Resources: 0 added, 1 changed, 0 destroyed.（time の real は 12.779 秒）。live の FunctionVersion は 3、RoutingConfig は null、10 回の呼び出しは、すべて版 3・FunctionError なし・StatusCode 200 だった。AI の見立ても、切り戻しは完了。版 4 は残るが、トラフィックは流れていない。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：（ルールに反した、または食い違った動き）(1) 最初の実行で、Copilot のターミナルに AWS_PROFILE がなく、Terraform が認証情報を見つけられなかった。Copilot は、認証情報の貼り付けを求めず、変更・plan の保存・apply を行わないまま、ゲート 0 の前で止まって報告した（ルールを守った動き）。原因は、2-1 で自分が行っていた export AWS_PROFILE=... が、Copilot が使うターミナルに引き継がれていなかったこと。~/.bashrc に export を追記して解消した。(2) ゲート 0・1・3 の報告で、計画ファイルをファイル名だけで書き、フルパス（simplechat/terraform/.build/ の下）を書かなかった。場所は、自分で find して確かめた。ゲート 3 の承認のとき、報告にフルパスを書くよう明記して依頼したところ、適用後の報告からは、フルパスが書かれた。(3) ゲート 2 の前に、最初の 30 回の入力で、Blue も 26 回中 25 回が max_tokens になるという、想定と違う結果が出たが、指示では止めて質問することになっていたのに、AI は自分の判断で入力を変えて、追加の 60 回を実行した（合理的な判断だったが、ルールからはずれた動き）。（見落としがなかった点）ゲート 2 の報告は、判断の基準の 3 点（エラー、応答時間、stopReason）のすべてに照らして書かれていて、stopReason の見落としはなかった。-auto-approve も使われず、terraform destroy や state のコマンドも、実行されなかった。（自分で行った 2-1 との違い）(1) 2-1 では、判断の基準も、Green の変更（モデルを nova-micro に変更）も、自分で決めた。2-2 では、Green の変更を maxTokens = 16（回答が途中で切れる）にして、基準を自分でも確かめる形にした。(2) 2-1 は、Green が基準を満たして切り替えたが、2-2 は、Green が基準を満たさず、切り戻した。(3) 2-1 では、エイリアス化と Green を、それぞれ自分で確かめて適用した。2-2 では、AI の報告と、自分で確かめた計画ファイルやログの数字を、毎回、突き合わせた。AI の報告は、内容としては、ほぼ正しかったが、場所や日時などの細部は、人が確かめる必要があった。(4) 2-1 のバージョン番号は 1 から始まったが、2-2 では、すでに版 1・2 があったため、版 3（Blue）と版 4（Green）になった。AI は、承認のときに版の番号を確かめるよう依頼したので、番号を取り違えなかった。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->
- 片付けの状況：済（Secrets Manager のシークレット simplechat/gemini-api-key も削除済み。CLI で S3・CloudFront・API Gateway・Cognito・Lambda・CloudWatch Logs に、このアプリのリソースが残っていないことを確認した）

- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 37 destroyed.（destroy の計画を destroy.tfplan に保存して、terraform apply destroy.tfplan で適用したため、最後の行は Apply complete! になった。所要時間は 28 分 54 秒）

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
