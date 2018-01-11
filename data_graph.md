# クラス名
data_graph

# メンバー
ArrayList\<[[Node]]\> nodes;

ArrayList\<[[Edge]]\> edges;

data_extractt de;

int[] table;

display disp;

boolean data_graph_complete=false;

# コンストラクタ
data_graph(data_extract_de)
nodes,edgesを初期化
de=_de;
disp=de.disp;

# メソッド
### void make_data_graph(ArrayLIst\<[[Beads]]\> _points(引数はなし));
data_graphのデータを整える。

_points : はビーズのポイント列のデータ．ジョイントなどのデータも整備されている前提とする．

### void JointOrientation();
Jointの向きによって名前をつける

### void add_half_point_Joint();
動かすことができるようにするためにJointとJointの間にhalf_Jointを加える

### int findtrueJointInPoints(int j,int c);
再帰でhalf_JointではなくJointを返す

### int findNeighborJointInPoints(int j,int c);
再帰でJointの隣の点を返す

### private int countNeighborJointInPoints(int j,int c,int count)
再帰でJointのお隣の点の番号を返す

### int get_half_position(int j,int c,int count)
再帰でJointとJointの間の中間の点の番号を返す

### void getNodes()
Nodeの数を数える

### private void testFindNextJoint()
//デバック

### int findJointInPoints(int j,int c) 
Jointを探す

### int findk(Beads joint, int j)
腕の数を返す

### int getNodesFromPoint(int p)

### void getEdges(ArrayList<Edge> edges)

### void modifyArmsOfAlignments(Edge e)

### void modify()

### void rotation_shape_modifier(ArrayList<Node> nodes, ArrayList<Edge> edges) 
円を自動で回転させる

### float get_rangewidth_angle(float x1, float y1, float x2, float y2, float x3, float y3, float x4, float y4) 

### float coordinate_bezier(float a, float c, float e, float g, float t) 

### float angle(float ax, float ay, float bx, float by, float cx, float cy) 

### float naibun(float p, float q, float t) 

### void set_nodes_edges()

### void drawNodes()

### float hypot(float x,float y)
