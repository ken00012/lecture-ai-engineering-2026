# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
  - STEP 1 ：合格
  - STEP 2 ：不合格
  - STEP 3 ：合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
  - git_dirtyがFalseからTrueになった
  - トレースから、step1,2ともに検索のやり方は同じであることがわかる。
  よって、指示の変更によって出典が消えたのが原因と言える。
- 気づき・疑問：
  - ~~MLFlowのrunの名前の付け方は自動なのか？step2のrunの名前は「出典の指示なし」とある。上記の回答そのままであることが気になった。~~ 
  - ターミナルで実行しているときに名前を付けられるということがわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
  - app.gate.py に 回答中の「第N回・PDF p.N」を検索結果と照合するルール cited_pages_retrieved を追加した。
  - tests/test_gate.pyに複数ページの正当な出典と、未取得ページの出典をテストで確認できるようにした。
  - uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)}))"
  - uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加
- 結果：
  - 期待通り、Falseを確認できた。{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}
  - 合格。
- 気づき・疑問：
  - パラメータが増えたことが確認できた。
  - MLflowを使うと、エージェントのパラメータや設定などを変更したときの比較が簡単にできるということがわかった。
