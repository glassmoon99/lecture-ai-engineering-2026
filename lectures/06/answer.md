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

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
