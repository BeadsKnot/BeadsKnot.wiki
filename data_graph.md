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

### void JointOrientation(引数はなし);

### void add_half_point_Joint(引数はなし);

### int findtrueJointInPoints(int j,int c);

### int findNeighborJointInPoints(int j,int c);

### private int countNeighborJointInPoints(int j,int c,int count)

### int get_half_position(int j,int c,int count)

### void getNodes()

### private void testFindNextJoint()
//デバック

### int findJointInPoints(int j,int c) 

### int findk(Beads joint, int j)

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
