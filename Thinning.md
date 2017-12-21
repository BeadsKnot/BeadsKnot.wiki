# クラス名
Thinning

## メンバ
data_extract DE;

int w,h;

int d_new[][];

ArrayList<Nbh> cross;

int[] pt_tag2 ;

int[] pt_tag1 ;

int[] pt_prev ;

boolean[] pt_left ;

boolean[] pt_treated ;

boolean[] nbh_left ;

int[][] pt_nhd ;

int[][] pt_row ;

int cancel_loop_phase=0;

## コンストラクタ
### Thinning(data_extract _de)

## メソッド
### boolean getThinningExtraction()
### void get_edge_data_thinning()
### boolean do_thinning()
### void find_next_point_on_thinning_graph(int p)
### void step_on_thinning_graph(int p, int x, int y, int count) 
### boolean is_Beads_id(int num)
### int addToPoints(int _x, int _y)
### boolean addToNbh_WithoutCheck(int i1, int i2) 
### void cancel_loop()
### void fill_pt_tag1(int p, int i)
### void fill_pt_tag2(int p, int i, int prev)
### void fill_pt_treated(int p) 
### boolean find_crossing()
### boolean is_near_two_points(int p, int q,int cc) 
### int find_next(int prv, int nw)
### void find_crosspt_from_cross_new()
### int find_near_points(int p, int q,int cc) 


