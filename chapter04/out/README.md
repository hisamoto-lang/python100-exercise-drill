# 第4章 実行結果

## 準備

```text
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'sub_tokens: [[[], []], [[], []], [[], []], [[], []], [[], []], [[], []]]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_heads: (0, 2)' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_bi_labels: ['B', 'I', 'B', 'I', 'I', 'I']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_position_types: ['SEM_HEAD', 'SYN_HEAD', 'ROOT', 'SYN_HEAD', 'SYN_HEAD', 'CONT']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clauses: {2: [0, 1, 2, 3, 4, 5]}' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clause_heads: [2, 2, 2, 2, 2, 2]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'sub_tokens: [[[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []]]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_heads: (0, 2, 4, 6, 8, 14)' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_bi_labels: ['B', 'I', 'B', 'B', 'I', 'I', 'B', 'I', 'B', 'I', 'I', 'I', 'I', 'I', 'B', 'I', 'I', 'I']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_position_types: ['SEM_HEAD', 'CONT', 'SEM_HEAD', 'CONT', 'SEM_HEAD', 'SYN_HEAD', 'SEM_HEAD', 'SYN_HEAD', 'SEM_HEAD', 'SYN_HEAD', 'SYN_HEAD', 'CONT', 'SYN_HEAD', 'SYN_HEAD', 'ROOT', 'SYN_HEAD', 'SYN_HEAD', 'CONT']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clauses: {14: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17]}' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clause_heads: [14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14, 14]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'sub_tokens: [[[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []]]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_heads: (0, 3, 5)' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_bi_labels: ['B', 'I', 'I', 'B', 'I', 'B', 'I', 'I']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_position_types: ['SEM_HEAD', 'SYN_HEAD', 'SYN_HEAD', 'SEM_HEAD', 'SYN_HEAD', 'ROOT', 'SYN_HEAD', 'CONT']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clauses: {5: [0, 1, 2, 3, 4, 5, 6, 7]}' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clause_heads: [5, 5, 5, 5, 5, 5, 5, 5]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'sub_tokens: [[[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []]]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_bi_labels: ['B', 'I', 'I', 'B', 'I', 'B', 'I', 'I', 'I']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_position_types: ['SEM_HEAD', 'SYN_HEAD', 'CONT', 'SEM_HEAD', 'SYN_HEAD', 'ROOT', 'SYN_HEAD', 'CONT', 'CONT']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clauses: {5: [0, 1, 2, 3, 4, 5, 6, 7, 8]}' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clause_heads: [5, 5, 5, 5, 5, 5, 5, 5, 5]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'sub_tokens: [[[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []]]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_heads: (0, 2, 4, 6, 8)' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_bi_labels: ['B', 'I', 'B', 'I', 'B', 'I', 'B', 'I', 'B', 'I', 'I', 'I', 'I']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_position_types: ['SEM_HEAD', 'SYN_HEAD', 'SEM_HEAD', 'CONT', 'SEM_HEAD', 'SYN_HEAD', 'SEM_HEAD', 'SYN_HEAD', 'ROOT', 'SYN_HEAD', 'CONT', 'SYN_HEAD', 'CONT']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clauses: {2: [0, 1, 2, 3], 8: [4, 5, 6, 7, 8, 9, 10, 11, 12]}' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clause_heads: [2, 2, 2, 2, 8, 8, 8, 8, 8, 8, 8, 8, 8]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'sub_tokens: [[[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []], [[], []]]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_heads: (0, 2, 9, 11)' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_bi_labels: ['B', 'I', 'B', 'I', 'I', 'I', 'I', 'B', 'I', 'I', 'I', 'B', 'I', 'I', 'I', 'I']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'bunsetu_position_types: ['SEM_HEAD', 'SYN_HEAD', 'SEM_HEAD', 'SYN_HEAD', 'CONT', 'SYN_HEAD', 'CONT', 'CONT', 'CONT', 'SEM_HEAD', 'SYN_HEAD', 'ROOT', 'SYN_HEAD', 'CONT', 'SYN_HEAD', 'CONT']' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clauses: {11: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]}' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
/tmp/ipykernel_700/1456055394.py:6: UserWarning: [W102] Skipping unsupported user data 'clause_heads: [11, 11, 11, 11, 11, 11, 11, 11, 11, 11, 11, 11, 11, 11, 11, 11]' while merging docs.
  doc = Doc.from_docs(list(nlp.pipe(text.strip().splitlines())))
```

## 30. 動詞

```text
激怒
邪智
除か
なら
決意
わから
ある
吹き
遊ん
暮し
来
対し
あっ
```

## 31. 動詞の原形

```text
激怒	激怒
邪智	邪智
除か	除く
なら	なる
決意	決意
わから	わかる
ある	ある
吹き	吹く
遊ん	遊ぶ
暮し	暮す
来	来る
対し	対する
あっ	ある
```

## 32. 「AのB」

```text
邪智暴虐の王
村の牧人
```

## 33. 係り受け解析

```text
メロス	激怒
は	メロス
激怒	ROOT
し	激怒
た	激怒
。	激怒
必ず	除か
、	必ず
かの	暴虐
邪智	暴虐
暴虐	王
の	暴虐
王	除か
を	王
除か	決意
なけれ	除か
ば	なけれ
なら	なけれ
ぬ	なけれ
と	除か
決意	ROOT
し	決意
た	決意
。	決意
メロス	わから
に	メロス
は	メロス
政治	わから
が	政治
わから	ROOT
ぬ	わから
。	わから
メロス	牧人
は	メロス
、	メロス
村	牧人
の	村
牧人	ROOT
で	牧人
ある	で
。	牧人
笛	吹き
を	笛
吹き	暮し
、	吹き
羊	遊ん
と	羊
遊ん	暮し
で	遊ん
暮し	ROOT
て	暮し
来	て
た	暮し
。	暮し
けれど	敏感
も	けれど
邪悪	敏感
に	邪悪
対し	に
ては	に
、	邪悪
人	倍
一	倍
倍	敏感
に	倍
敏感	ROOT
で	敏感
あっ	で
た	敏感
。	敏感
```

## 34. 主述の関係

```text
激怒した
牧人である
```

## 35. 係り受け木

![係り受け木](35-dependency.svg)

## 36. 単語の出現頻度

```text
の	70678
に	51344
は	42799
が	36634
を	31586
て	30121
た	29201
で	28590
と	27945
し	25022
年	19754
れ	11526
いる	11342
さ	10339
ある	9784
も	9367
する	7764
から	6999
月	5757
や	5473
```

## 37. 名詞の出現頻度

```text
年	19754
月	5757
こと	3812
日本	3145
政府	2949
ため	2604
世界	2540
大統領	2419
1	2406
語	2375
2	2162
3	2059
経済	1931
独立	1763
国民	1620
政権	1602
国家	1579
人口	1560
関係	1550
4	1537
```

## 38. TF・IDF

```text
名詞	TF	IDF	TF-IDF
天皇	0.002874	2.805379	0.008063
倭国	0.001518	4.820282	0.007319
列島	0.002115	3.115533	0.006589
明治	0.002495	2.422386	0.006043
倭	0.001139	4.820282	0.005489
朝鮮	0.001898	2.805379	0.005325
琉球	0.001193	4.414816	0.005267
沖縄	0.001247	3.721669	0.004642
中国	0.005152	0.878700	0.004527
昭和	0.001681	2.680215	0.004506
日本書紀	0.000813	5.513429	0.004485
韓国	0.002278	1.849867	0.004213
秒	0.000759	5.513429	0.004186
台湾	0.002657	1.562185	0.004151
平成	0.001410	2.874371	0.004053
北海道	0.001464	2.680215	0.003924
アイヌ	0.000813	4.820282	0.003921
自民党	0.000705	5.513429	0.003887
日本	0.031508	0.119801	0.003775
国号	0.001518	2.422386	0.003678
```

## 39. Zipfの法則

![Zipfの法則の両対数グラフ](39-zipf.png)
