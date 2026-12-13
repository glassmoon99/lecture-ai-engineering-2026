# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：

    # STEP1　[判定] 合格：退行ケースはすべて合格しました
    uv run --with mlflow==3.18.0 python -m app.gate
        [条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット b76e3fc
        [段階0] テストを実行します（LLM を呼びません）
        33 passed in 11.90s
        ベースラインから変わったもの: 参照データ、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.0 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.3 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.4 秒）
        [集計]
        退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
        出典付与率: 1.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.00（ベースライン 2.33）
        1回の質問の時間: 平均 2.6 秒・中央値 2.4 秒・最大 3.0 秒（ベースライン 平均 2.6 秒）
        [判定] 合格：退行ケースはすべて合格しました
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: b76e3fc）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/13 03:21:20 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

    # STEP2　[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
    uv run --with mlflow==3.18.0 python -m app.gate --name 出典の指示なし
        [条件] モデル gemini-3.5-flash-lite ／ 指示 864c23e405bc ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット b76e3fc（未コミットの変更あり）
        [段階0] テストを実行します（LLM を呼びません）
        33 passed in 8.77s
        ベースラインから変わったもの: 指示、参照データ、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.5 秒 ）
            回答の冒頭: 第1回講義資料によると、AIエンジニアリングの5つの工程は以下の通りです。  1. **問題設定**    - 入力と出力を決める    - 評価方法を決める …
        lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.3 秒 ）
            回答の冒頭: 第2回の資料によると、LoRAでは以下のように固定と学習を行います。  - **固定するもの（学習しないもの）**：   - 元の重み $W$ （本体はそのまま…
        lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 3 回・3.6 秒 ）
            回答の冒頭: 第3回講義資料によると、エージェントの「ループ」は、ツールの結果を自動的にモデルに入力する仕組みとして説明されています。  具体的には、以下の3つのステップのサ…
        [集計]
        退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
        出典付与率: 0.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.33（ベースライン 2.33）
        1回の質問の時間: 平均 2.8 秒・中央値 2.5 秒・最大 3.6 秒（ベースライン 平均 2.6 秒）
        [判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/13 03:51:03 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

    echo $?
        1
    
    # STEP3 [判定] 合格：退行ケースはすべて合格しました
    uv run --with mlflow==3.18.0 python -m app.gate --name 元に戻した
        [条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット b76e3fc（未コミットの変更あり）
        [段階0] テストを実行します（LLM を呼びません）
        33 passed in 16.34s
        ベースラインから変わったもの: 参照データ、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.8 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.3 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.4 秒）
        [集計]
        退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
        出典付与率: 1.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.33（ベースライン 2.33）
        1回の質問の時間: 平均 2.8 秒・中央値 2.8 秒・最大 3.4 秒（ベースライン 平均 2.6 秒）
        [判定] 合格：退行ケースはすべて合格しました
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: 元に戻した）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/13 04:07:36 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...


- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
    agent.py内のINSTRUCTIONより根拠を示すための指示が削除されたため、出典、および根拠の回などの
    情報を適切に得ることができず（出典付与率が0）になったため

- 気づき・疑問：
    回答が一意でないLLMに対して、回答品質を計測する手法が開発されていた事自体が自体が大きな気付きである。
    agent.pyのINSTRUCTIONの記載により品質が左右されるため、どのようにINSTRUCTIONを記載することが
    そのモデルにとって一番品質が良いか？という重要性を学んだ。
    疑問点としては、モデルが多様化・進化していく中、どのINSTRUNCTIONやそのテストの設定など、それぞれ
    作成していく必要があるのか？もしくは、AIが進化する流れでINSTRUCTIONも抽象化されていく、もしくは、
    LLM自体が取り込んでいくのか？という点が挙げられる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装
- やったこと：
    # 基礎　予備モデルとしてgemini-3.1-flash-liteを利用し、3回計測。
    # 実装 ゲートにルールを1つ追加し、回答に書いた「第N回・PDF p.N」のページが、その質問で検索したページに本当に含まれているか（検索していないページを出典にしていないか）を確かめるルールを設定。
    
- 結果：
    # 基礎　
    ## 予備モデル変更：[判定] 合格：退行ケースはすべて合格しました。そのため品質面で予備モデルとしての利用は、可能だと判断できる。但し、応答時間が長くなることを受容する必要がある。

    AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name 予備モデル
        [条件] モデル gemini-3.1-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 2f9643c
        [段階0] テストを実行します（LLM を呼びません）
        33 passed in 8.89s
        ベースラインから変わったもの: モデル、参照データ、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        --- 1 回目 ---
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・8.0 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・15.3 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・7.8 秒）
        --- 2 回目 ---
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.4 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・6.9 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・10.9 秒）
        --- 3 回目 ---
        レート制限に達しました。1分ほど待ってから再実行してください。（30 秒待って再実行します）
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・5.5 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・6.2 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・17.7 秒）
        [集計]
        退行ケースの合格率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
        出典付与率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.67（ベースライン 2.33）
        1回の質問の時間: 平均 9.1 秒・中央値 7.8 秒・最大 17.7 秒（ベースライン 平均 2.6 秒）
        [判定] 合格：退行ケースはすべて合格しました
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: 予備モデル）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/13 04:27:52 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

    # 実装
    ## 検証結果：2つ目の実行で'cited_pages_retrieved': Falseを確認
        vscode ➜ /workspaces/aie-exercises (lec08) $ uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.52）', ['search_materials'], [], 2, {(2, 52)}))"
        {'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}

        vscode ➜ /workspaces/aie-exercises (lec08) $ uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)}))"
         {'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}

    ## 対応テスト:[判定] 合格：退行ケースはすべて合格しました。
    uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加
        [条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 2f9643c（未コミットの変更あり）
        [段階0] テストを実行します（LLM を呼びません）
        33 passed in 11.64s
        ベースラインから変わったもの: 参照データ、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.4 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.7 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.8 秒）
        [集計]
        退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
        出典付与率: 1.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.00（ベースライン 2.33）
        1回の質問の時間: 平均 2.6 秒・中央値 2.7 秒・最大 2.8 秒（ベースライン 平均 2.6 秒）
        [判定] 合格：退行ケースはすべて合格しました
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: ルールを追加）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/13 05:18:36 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...


- 気づき・疑問：
    基礎での予備モデルの変更に関して、品質面では合格することができた。
    一方、応答時間が変更前から比べると遅延が目立つ。提供する側がどの程度の応答時間を許容するかにより、予備モデルとして利用できるかは変わってくると考える。
    実装では、出典から取り出されていたページが、すべて `retrieved` に含まれていれば合格とするルールをgate.pyに追加した。
    最終確認では、合格として出力されたが、出典元の情報がretrievedに含まれていない場合、単に合格とするのは課題できないかと感じた。
    Retrievedに含まれていない過去との捕捉情報、もしくは、自動的に含めるという改善も今後は必要ではないかと感じた。
