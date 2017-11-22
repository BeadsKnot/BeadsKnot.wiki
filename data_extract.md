# クラス名
data_extract

# メンバー
> PImage image;

> ArrayList\<[[Nbh]]\> nbhs;

> ArrayList\<[[Beads]]\> points;

>  transform tf;

# コンストラクタ
data_extract(int _h, int _w, PImage _img); 

> (_h，_w) : は画面のサイズ（画像のサイズではない）

> _img は対象となる画像ファイル

>  tf=new transform(this);
  
# メソッド
## int addToNbhs(int nn, int mm)

線を追加する

## int addToPoints(int u, int v) 
点を追加する

## int connected(int nn, int mm) 
線がつながっているか

## void copy_area(int x, int y) 
正方形を用いて線を抽出する

## void countNbhs() 
線を数える

## void drawNbhs() 
線を書く

## void drawPoints() 
点をかく

## int duplicateNbhs(int nn, int mm) 
線が重複しているかどうかを調べる

## void fillgap() 
点と点の距離の最小を記録し、最小の距離の点が1本さんならばその点と点をつなげる

## void FindJoint() 
jointを探す

## void jointAddToNbhs() 
jointに関しての線を追加

## void make_data_extraction(PImage image) 
データ抽出をする

## boolean Ofutarisama() 
みんなお二人様だったか確認
 
## void removePoint(int u) 
点を消す

## void removePoint2(int u) {
点を消したときにその点についている線を消す

## void removethrone() 
とげを除く

## int thickness() 
線の太さの平均を計算してくれる
  


