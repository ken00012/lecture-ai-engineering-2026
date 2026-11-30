# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - stepによって、呼び出している関数が異なる。
  - より外部に、汎化された関数だと、引数が増えていそうな印象をもつ

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - mcpserver.pyに
以下のコマンドを実行した。get_lecture_summary のmcpを追加して、実行した。

server.tool()(tools.get_lecture_summary)
git status
uv run python -m app.mcp_agent --list-tools
uv run python -m app.mcp_agent --trace \
"第2回では何を学びますか? "
uv run pytest -q

- 結果：
期待通り、最後の方に[tool call] glossary_get_lecture_summary({'lecture': 2})が出力された。
- 気づき・疑問：
- mcpを活用することで、外部のエージェントやシステムを有効活用することができるということがわかった。
