# クラス名
data_extract

# メンバー
 PImage image;// サイズに合わせて拡大した元画像

 ArrayList\<[[Nbh]]\> nbhs;// 画像から得られた「点の隣接関係」 

 ArrayList\<[[Beads]]\> points; // 画像から得られた「ビーズ点」

[[transform]] tf; // ばねモデル

# コンストラクタ
data_extract(int _h, int _w, PImage _img); 

 (_h，_w) //画面のサイズ（画像のサイズではない）

 _img //　対象となる画像ファイル

  
# メソッド
## int addToNbhs(int nn, int mm)

線をNbhに追加する

## int addToPoints(int u, int v) 
点をPointsに追加する

## int connected(int nn, int mm) 
Points[nn]とPoints[mm]をつなぐ線があるならばその番号を返す

## void copy_area(int x, int y) 
(x,y)を左上として、サイズが()であるような正方形に制限して線を抽出する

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
  


