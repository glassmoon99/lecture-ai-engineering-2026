# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
    # app.agentのツールリスト
        モデルに見えているツール: 5 個
        [search_materials]
        [search_glossary]
        [get_lecture_summary]
        [make_quiz]
        [save_learning_log]
     
    # app.mcp_agentのツールリスト
        モデルに見えているツール: 1 個
        [glossary_search_glossary]

- STEP 2 の [tool call]：
    --- trace ---
    [tool call]   glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
    --- trace ---
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
 
- STEP 4 の [tool call]：
    --- trace ---
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})  
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets'})


- 気づき・疑問：
    Agentからツールを定義し呼び出すよりも、MCPにツール群を登録する事により、Agent毎にツール群の
    設定を行わなくて済む、またツールに対する定義の標準化が図れる。
    Agentが単体の場合は、直接ツールを設定しても、MCPを設定しても余り差がない。
    STEP3、STEP4の演習にてAWS関連については、適切にAWSのサイトを閲覧する様になっていたが、その
    判断ロジックがモデル依存になるのかが疑問に残った。例えば、MCPのツールとしてAWSサイトを登録した
    場合でもfetdch（探索）が利用されるケースはないのか？もしくは、そちらの方が適切なケースがないのか？など。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装
- やったこと：
    # 基礎
        下記の通り、glossary_get_lecture_summaryの追加を確認できた。
            [glossary_get_lecture_summary]
            指定した回（1始まりの整数）の講義の要点を返す。
    
            「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
            引数: {"lecture": {"title": "Lecture", "type": "integer"}}

        traceの結果よりglossary_get_lecture_summaryが呼び出されたことを確認し、テストでpassする事を確認した。
            --- trace ---
            [tool call]   glossary_get_lecture_summary({'lecture': 2})
            [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

            ## この回のねらい

            - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
            - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
            [usage] 入力 5,942 tokens / 出力 301 tokens / モデル応答 2 回
            vscode ➜ /workspaces/aie-exercises (lec06) $ uv run pytest -q
            ..........................                                                                 [100%]
            26 passed in 7.65s

    # 実装
    ## 引数が範囲外のとき
        uv run python -m app.mcp_agent --trace "第99回のクイズを作って"
        [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
        [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
        [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
        [model] gemini-3.5-flash-lite
        [tools] MCP サーバー（app/mcp_servers.json）
        ご指定の第99回は、この講座（AIE2026）の範囲外（存在しない回）であるため、確認問題を作成することができません。

        講座の実施回（通常の講義回など）を指定していただければ、対応する回のエージェントの知識や用語集から確 認問題を作成いたします。どの回のクイズをご希望でしょうか？

        --- trace ---
        [tool call]   glossary_make_quiz({'lecture': 99})
        [tool return] glossary_make_quiz -> {"error": "第99回の用語が見つかりません。"}…
        [usage] 入力 5,641 tokens / 出力 97 tokens / モデル応答 2 回

    ## 引数が範囲内のとき
        uv run python -m app.mcp_agent --trace "第6回のクイズを作って"
        [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
        [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
        [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
        [model] gemini-3.5-flash-lite
        [tools] MCP サーバー（app/mcp_servers.json）
        第6回の内容から確認問題を作成しました！ぜひ挑戦してみてください。

        ### 第6回 確認問題
        **Q. 「mcpServers設定」とは何ですか？**

        * **ヒント:** Claude DesktopやCursorなどのクライアント側で、使用するMCPサーバーをどのように定義・管理しているかを考えてみましょう。「app/mcp_servers.json」のようなファイルで、サーバーの起動コマンドや接 続先を指定する役割を持ちます。

        ---
        （答えを確認したい場合は、お気軽にお声がけください！）
        関連する回：第6回

        --- trace ---
        [tool call]   glossary_make_quiz({'lecture': 6})
        [tool return] glossary_make_quiz -> {"question": "「mcpServers設定」とは何ですか？", "answer": "使うMCPサーバーを列挙する設定ファイル。サーバーごとに名前と、起動コマンド（stdio）または接続先URL（HTTP） を書く。Claude …
        [usage] 入力 5,742 tokens / 出力 135 tokens / モデル応答 2 回

- 結果：
    make_quizをツールとして追加する事によりMCPサーバ経由での回答を実施する事ができた。
    範囲外の時にもその旨を指摘する事ができ、範囲内の時の回答も確認する事ができた。
- 気づき・疑問：
    mcp_servers.jsonは、Agentが利用するMCPサーバの情報が記載されたファイルであること。
    mcp_server.pyは、MCPサーバー本体。ツールを実装・公開するプログラムであること。
    追加したmake_quiz関数については、mcp_server.pyにも関数の指定以外にも定義を追加したが、
    tools.pyでmake_quiz関数を定義し、コーディングする部分との違い、つまりどちらのファイルに
    コーディングすべきかが疑問に残った。
