## 6.2.2 k分割交差検証
トレーニングデータをk分割して、そのうちの1つをテストに使う
テストデータをどれにするかでk回学習、評価する。
k回の評価点の平均が最終スコア。

StratifiedKFold クラス、
または、cross_val_score 関数でより簡単にできる。

## 6.3.1 learning curve
トレーニングデータ数を横軸として性能をプロット

## 6.3.2 validation curve
ハイパーパラメータを横軸として性能をプロット

## 6.4.1 グリッドサーチ
ハイパーパラメータの色々な組み合わせに対して交差検証を行う。

## 6.4.2 入れ子式交差検証
内側ループでパラメータ調整、外側ループで評価。
cross_val_score 関数に内側ループに相当する GridSerarchCV インスタンスを渡すことでできる。

## 6.5.1 混同行列
confusion_matrix 関数で作成できる。
* True Positive：真陽性
* False Positive：偽陽性
* True Negative：真陰性
* False Negative：偽陰性

Positive, Negative は予測結果
True, False は予測の正否

## 6.5.2 適合率と再現率
指標が色々ある。
* 適合率 TP / (TP + FP), 陽性判定したうち、本当に陽性だった割合（偽陽性があると下がる）
* 再現率 TP / (TP + FN), 陽性であるもののうち、陽性と予測した割合（偽陰性があると下がる）
* F1スコア : 適合率と再現率の調和平均

> 適合率と再現率はトレードオフの関係にある。  
> http://ibisforest.org/index.php?F%E5%80%A4   
> http://zellij.hatenablog.com/entry/20120214/p1

## 6.5.3 ROC曲線
* ROC曲線がどうやって計算されているのか分からない

> 1回の推定で計算できるのは1点だけに思えるが。  
> テストデータセットに対する推定確率 {p(x_n=0)} と 正解 {t_n} だけで出している。

> 累積確率のグラフで識別閾値を動かしながらプロットするイメージ  
> https://qiita.com/kenmatsu4/items/550b38f4fa31e9af6f4f  
> http://www.randpy.tokyo/entry/roc_auc
