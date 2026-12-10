# 第2章 実行結果

## 10. 行数のカウント

```text
2780
wc と一致
```

## 11. 先頭からN行を出力

```text
Mary	F	7065	1880
Anna	F	2604	1880
Emma	F	2003	1880
Elizabeth	F	1939	1880
Minnie	F	1746	1880
Margaret	F	1578	1880
Ida	F	1472	1880
Alice	F	1414	1880
Bertha	F	1320	1880
Sarah	F	1288	1880
head と一致
```

## 12. 末尾のN行を出力

```text
Liam	M	19837	2018
Noah	M	18267	2018
William	M	14516	2018
James	M	13525	2018
Oliver	M	13389	2018
Benjamin	M	13381	2018
Elijah	M	12886	2018
Lucas	M	12585	2018
Mason	M	12435	2018
Logan	M	12352	2018
tail と一致
```

## 13. タブをスペースに置換

```text
Mary F 7065 1880
Anna F 2604 1880
Emma F 2003 1880
Elizabeth F 1939 1880
Minnie F 1746 1880
Margaret F 1578 1880
Ida F 1472 1880
Alice F 1414 1880
Bertha F 1320 1880
Sarah F 1288 1880
head と tr の結果に一致
```

## 14. 1列目を出力

```text
Mary
Anna
Emma
Elizabeth
Minnie
Margaret
Ida
Alice
Bertha
Sarah
head と cut の結果に一致
```

## 15. ファイルをN分割する

```text
ch02_parts/part_00.txt 278
ch02_parts/part_01.txt 278
ch02_parts/part_02.txt 278
ch02_parts/part_03.txt 278
ch02_parts/part_04.txt 278
ch02_parts/part_05.txt 278
ch02_parts/part_06.txt 278
ch02_parts/part_07.txt 278
ch02_parts/part_08.txt 278
ch02_parts/part_09.txt 278
split と分割数・結合結果が一致
```

## 16. ランダムに各行を並び替える

```text
William	M	44860	1962
Barbara	F	33605	1955
Ashley	F	43478	1991
Carol	F	26164	1950
David	M	63718	1968
John	M	46734	1934
Mary	F	71638	1923
Florence	F	2444	1888
Robert	M	2415	1880
Karen	F	32485	1963
shuf と行の内容・出現回数が一致
```

## 17. １列目の文字列の異なり

```text
Abigail
Aiden
Alexander
Alexis
Alice
Amanda
Amelia
Amy
Andrew
Angela
Anna
Annie
Anthony
Ashley
Austin
Ava
Barbara
Benjamin
Bertha
Bessie
Betty
Brandon
Brian
Brittany
Carol
Carolyn
Charles
Charlotte
Chloe
Christopher
Clara
Crystal
Cynthia
Daniel
David
Deborah
Debra
Donald
Donna
Doris
Dorothy
Edward
Elijah
Elizabeth
Emily
Emma
Ethan
Ethel
Evelyn
Florence
Frances
Frank
Gary
George
Hannah
Harper
Harry
Heather
Helen
Henry
Ida
Isabella
Jacob
James
Jason
Jayden
Jeffrey
Jennifer
Jessica
Joan
John
Joseph
Joshua
Judith
Julie
Justin
Karen
Kathleen
Kelly
Kimberly
Larry
Laura
Lauren
Liam
Lillian
Linda
Lisa
Logan
Lori
Lucas
Madison
Margaret
Marie
Mark
Mary
Mason
Matthew
Megan
Melissa
Mia
Michael
Michelle
Mildred
Minnie
Nancy
Nicholas
Nicole
Noah
Oliver
Olivia
Pamela
Patricia
Rachel
Rebecca
Richard
Robert
Ronald
Ruth
Samantha
Sandra
Sarah
Scott
Sharon
Shirley
Sophia
Stephanie
Steven
Susan
Tammy
Taylor
Thomas
Tracy
Tyler
Virginia
Walter
William
cut、sort、uniq の結果に一致
```

## 18. 各行の1列目の文字列の出現頻度を求め、出現頻度の高い順に並べる

```text
118 James
111 William
108 John
108 Robert
92 Mary
75 Charles
74 Michael
73 Elizabeth
70 Joseph
60 Margaret
58 George
58 Thomas
57 David
51 Richard
45 Helen
43 Christopher
43 Frank
41 Anna
40 Edward
39 Ruth
38 Patricia
37 Matthew
36 Dorothy
35 Emma
32 Barbara
31 Daniel
31 Joshua
26 Emily
26 Jennifer
26 Linda
26 Sarah
25 Jacob
25 Jessica
24 Betty
24 Mildred
24 Susan
23 Ashley
23 Henry
22 Nancy
21 Andrew
20 Amanda
20 Donald
20 Florence
20 Marie
19 Samantha
18 Karen
18 Lisa
18 Madison
18 Melissa
18 Olivia
17 Abigail
17 Stephanie
16 Ethel
16 Mark
16 Sandra
15 Angela
15 Carol
15 Ethan
15 Frances
15 Heather
15 Isabella
15 Michelle
14 Amy
14 Ava
14 Kimberly
14 Shirley
13 Brian
13 Deborah
13 Hannah
13 Jason
13 Nicole
13 Sophia
13 Virginia
12 Bertha
12 Donna
12 Minnie
11 Cynthia
10 Alice
10 Brittany
10 Doris
10 Mia
10 Nicholas
10 Noah
10 Ronald
9 Debra
9 Joan
9 Tyler
8 Alexander
8 Alexis
8 Clara
8 Ida
8 Judith
8 Mason
8 Taylor
7 Brandon
7 Harry
7 Liam
7 Sharon
7 Steven
7 Tammy
6 Anthony
5 Annie
5 Charlotte
5 Gary
5 Jayden
5 Jeffrey
4 Austin
4 Benjamin
4 Chloe
4 Justin
4 Kathleen
4 Lillian
3 Aiden
3 Elijah
3 Evelyn
3 Harper
3 Megan
2 Amelia
2 Bessie
2 Larry
2 Lauren
2 Logan
2 Oliver
2 Rebecca
1 Carolyn
1 Crystal
1 Julie
1 Kelly
1 Laura
1 Lori
1 Lucas
1 Pamela
1 Rachel
1 Scott
1 Tracy
1 Walter
cut、uniq、sort の結果に一致
```

## 19. 3列目の数値の降順に各行を並び替える

```text
Linda	F	99689	1947
Linda	F	96211	1948
James	M	94757	1947
Michael	M	92704	1957
Robert	M	91640	1947
Linda	F	91016	1949
Michael	M	90656	1956
Michael	M	90517	1958
James	M	88584	1948
Michael	M	88528	1954
sort と全行が一致
```
