## クラス名
Edge

## メンバー
 private int h;//node

private int i;//edge

private int j;//node

private int k;//edge

## コンストラクタ
Edge(int _h,int _i,int _j,int _k);
メンバー変数h,i,j,kの初期化

## メソッド
### int getH()
### int getI()
### int getJ()
### int getK()
### void drawEdgeBezier(ArrayList<Node> nodes, double l, double t, double r, double b)
//　node と node をつなぐ曲線を描く
### private double naibun(double p, double q, double t)
内分点の座標を求める（x座標，y座標共用）
### private double coordinate_bezier(double a, double c, double e, double g, double t)
4点ベジエの内点の座標を求める（x座標，y座標共用）
### private void drawCubicBezier(double hx, double hy, double ix, double iy, double jx, double jy, double kx, double ky)
使途不明（未実装）
###  private double angle(double ax, double ay, double bx, double by, double cx, double cy) 
折れ線の曲がり角（外角＝曲率）を計算
### private double get_rangewidth_angle(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4)
4点ベジエの曲率の総和を求める
### void scaling_shape_modifier(ArrayList<Node> nodes)
四本の線の長さを変えることで形を整える
### private double dist(double x1,double y1,double x2,double y2)
2点間の距離(processingでは不要な関数)
### void rotation_shape_modifier(ArrayList<Node> nodes, ArrayList<Edge> edges)
ベジエが自然になるようにNodeを回転させる
### private double getXIntersectionWithInterval(double ox, double oy, double sx,double sy, double tx,double ty)

### double getXIntersectionWithBezier(double ox, double oy, ArrayList<Node> nodes)

### void setDrawOn(ArrayList<Node> nodes, ArrayList<Edge> edges)

### String getName()
