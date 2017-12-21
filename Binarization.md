# クラス名
Binarization

## メンバー
 data_extract de;//上位のdata_extract

 int threshold;


## コンストラクタ
### Binarization(data_extract _de) ;
de = _de;

threshold = 150;

## メソッド
### void getBinarized(PImage image)
二値化をする関数

### int getThreshold(PImage image)
二値化をするための閾値を定める関数

