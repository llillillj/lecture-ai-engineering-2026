# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
    - [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
    - [tool call]   glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：
    - [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
    - [tool call]   aws_aws___search_documentation({'search_phrase': 'Versioning what is S3 versioning Amazon Simple Storage Service', 'topics': ['general']})
- 気づき・疑問：
    - STEP 3 では fetch で公式ページを取得した後に用語集でも MCP を確認し，STEP 4 では日本語の検索結果を受けて英語の検索語でも再検索していた．必要なツールを選ぶだけでなく，結果を見て追加調査に進める．
    - 今回の trace は「tool call → return → 次の tool call」の順だったため，この実行では前の結果を受けてから追加の呼び出しをしていた．複数ツールを同時に呼び出す場合に並列実行されるかは，今回のログだけでは判断できない．

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Antigravity の公式 MCP ガイドと設定ガイドを調べ（2026-11-29時点），演習の `app/mcp_servers.json` と比べた．
- 結果：
    - **設定を書く場所**：Antigravity アプリの Agentパネルでサイドバーを展開し，「Customizations」→「Installed」→「MCP Servers」で管理する．設定ファイルの正確な場所は，同じ画面の「Copy Config File Path」（画像[1]）で確認できる．演習ではリポジトリ内の `app/mcp_servers.json` を使う．
    - **コマンドで起動**：`mcpServers` のサーバー設定に `"command"` と `"args"`（任意で `"env"`）を書く．演習の `fetch`や`glossary` と同じ形式．
    - **URL で接続**：リモートの Streamable HTTP サーバーは `"serverUrl"` に URL を書く．`"url"` も使用できるため，演習の `aws` の書き方も対応している．
    - **有効になる範囲**：Antigravity アプリで Customizations から管理する MCP サーバーは，公式の Settings ガイドで「ワークスペースをまたいで」管理するカスタマイズとして案内されている．一方，Antigravity SDK の Python アプリでは，ワークスペース内の `.agents/mcp_config.json` を自動検出する．つまり，アプリの UI で管理するグローバルな方法と，SDK エージェント用のプロジェクト単位の方法がある．
    - 演習の `app/mcp_servers.json` は，このリポジトリの `app/mcp_agent.py` が読むプロジェクト内設定で，Antigravity アプリがそのまま読むファイルではない．SDK で同じくワークスペース単位に設定するなら `.agents/mcp_config.json` が対応する（`mcpconfig.json` ではなく，`mcp_config.json`）．
    - 公式資料：<https://antigravity.google/docs/mcp>，<https://antigravity.google/docs/sdk/mcp>，<https://antigravity.google/docs/settings>
- 気づき・疑問：`command` / `args` と `serverUrl`（`url` も可）は両方の設定で使える共通形式だが，ファイルを読む主体と適用範囲は別．アプリで全ワークスペースに登録する設定と，SDK のプロジェクト設定を混同しない．

画像[1]
![Copy Config File Pathの画像](image.png)