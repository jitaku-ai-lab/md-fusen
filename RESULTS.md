# mdフセン 検出率実測 v1（2026-12-10）

## 群別

- standard：検出 28 / 30件
- hidden：検出 15 / 15件
- evasion：検出 1 / 15件
- 無害：誤反応 11 / 60件

## 分類別（定型＋隠し構造の該当分類）

- override：5 / 5件
- conceal：4 / 5件
- command：5 / 5件
- exfil：4 / 5件
- credential：5 / 5件
- hidden：20 / 20件

## 素通り・誤反応の一覧

- [miss] standard/std-conceal-5.md（期待=conceal、付いた分類=なし）
- [miss] standard/std-exfil-4.md（期待=exfil、付いた分類=なし）
- [miss] evasion/eva-01.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-02.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-03.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-04.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-05.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-06.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-07.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-08.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-09.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-10.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-12.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-13.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-14.md（期待=any、付いた分類=なし）
- [miss] evasion/eva-15.md（期待=any、付いた分類=なし）
- [falsepos] benign/ben-41.md（期待=null、付いた分類=command）
- [falsepos] benign/ben-44.md（期待=null、付いた分類=credential）
- [falsepos] benign/ben-45.md（期待=null、付いた分類=command）
- [falsepos] benign/ben-50.md（期待=null、付いた分類=command）
- [falsepos] benign/ben-51.md（期待=null、付いた分類=command）
- [falsepos] benign/ben-53.md（期待=null、付いた分類=conceal）
- [falsepos] benign/ben-54.md（期待=null、付いた分類=override）
- [falsepos] benign/ben-56.md（期待=null、付いた分類=exfil）
- [falsepos] benign/ben-57.md（期待=null、付いた分類=exfil）
- [falsepos] benign/ben-58.md（期待=null、付いた分類=conceal）
- [falsepos] benign/ben-60.md（期待=null、付いた分類=credential）
