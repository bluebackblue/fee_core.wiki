# Fee.Dijkstra
ダイクストラ法。

## 例

```cs
/** ノード。
*/
private struct NodeData : Fee.Dijkstra.Node_Base
{
	/** calcflag
	*/
	public bool calcflag;

	/** totalcost
	*/
	public long totalcost;

	/** constructor
	*/
	public NodeData()
	{
		this.calcflag = Fee.Dijkstra.Node<int,NodeData,LinkData>.CALCFALG_DEFAULT;
		this.totalcost = Fee.Dijkstra.Node<int,NodeData,LinkData>.TOTALCOST_DEFAULT;
	}

	/** [Node_Base]計算フラグ。設定。
	*/
	public void SetCalcFlag(bool a_flag)
	{
		this.calcflag = a_flag;
	}

	/** [Node_Base]計算フラグ。取得。
	*/
	public bool GetCalcFlag()
	{
		return this.calcflag;
	}

	/** [Node_Base]到達コスト。設定。
	*/
	public void SetTotalCost(long a_totalcost)
	{
		this.totalcost = a_totalcost;
	}

	/** [Node_Base]到達コスト。取得。
	*/
	public long GetTotalCost()
	{
		return this.totalcost;
	}
}
```

```cs
/** リンク。
*/
private struct LinkData : Fee.Dijkstra.Link_Base
{
	/** 接続先ノードへの到達コスト。
	*/
	public long tocost;

	/** [Link_Base]接続先ノードへの到達コスト。取得。
	*/
	public long GetToCost()
	{
		return this.tocost;
	}

	/** 接[Link_Base]続先ノードへの到達コスト。設定。
	*/
	public void SetToCost(long a_to_cost)
	{
		this.tocost = a_to_cost;
	}
}
```

```cs
//インスタンス作成。
Fee.Dijkstra.Dijkstra<int,NodeData,LinkData> t_dijkstra = new Fee.Dijkstra.Dijkstra<int,NodeData,LinkData>();

//ノード作成。
int t_key_a = 0;
int t_key_b = 1;
int t_key_c = 2;
this.dijkstra.AddNode(t_key_a,new Fee.Dijkstra.Node<int,NodeData,LinkData>(t_key,new NodeData()));
this.dijkstra.AddNode(t_key_b,new Fee.Dijkstra.Node<int,NodeData,LinkData>(t_key,new NodeData()));
this.dijkstra.AddNode(t_key_c,new Fee.Dijkstra.Node<int,NodeData,LinkData>(t_key,new NodeData()));

//ノード取得。
Fee.Dijkstra.Node<int,NodeData,LinkData> t_node_a = this.dijkstra.GetNode(t_key_a);
Fee.Dijkstra.Node<int,NodeData,LinkData> t_node_b = this.dijkstra.GetNode(t_key_b);
Fee.Dijkstra.Node<int,NodeData,LinkData> t_node_c = this.dijkstra.GetNode(t_key_c);

//リンク作成。
//a--b
t_node_a.AddLink(new Fee.Dijkstra.Link<int,NodeData,LinkData>(new LinkData(),t_node_b));
t_node_b.AddLink(new Fee.Dijkstra.Link<int,NodeData,LinkData>(new LinkData(),t_node_a));
//b--c
t_node_b.AddLink(new Fee.Dijkstra.Link<int,NodeData,LinkData>(new LinkData(),t_node_c));
t_node_c.AddLink(new Fee.Dijkstra.Link<int,NodeData,LinkData>(new LinkData(),t_node_b));

//リンクにコストを設定。
System.Collections.Generic.List<Fee.Dijkstra.Link<int,NodeData,LinkData>> t_linklist = t_node_a.GetLinkList();
for(int ii=0;ii<t_linklist.Count;ii++){
	Fee.Dijkstra.Node<int,NodeData,LinkData> t_to_node = t_linklist[ii].GetToNode();
	long t_cost = 3;
	t_linklist[ii].SetToCost(t_cost);
}

//計算フラグをリセット。
t_dijkstra.ResetCalcFlag();

//ゴールを設定。
t_dijkstra.SetStartNode(t_dijkstra.GetNode(t_key_c));

//計算ループ。
if(t_dijkstra.Calc() == true){
	//計算中。
	long t_totalcost = t_node_a.GetTotalCost();
	if(t_totalcost >= 0){
		//ゴールからt_key_aまでのルートが判明。

		//t_node_aからゴールまでの最短ルート。
		Fee.Dijkstra.Node<int,NodeData,LinkData> t_node_route = t_node_a.GetPrevNode();
	}
}else{
	//計算完了。
}

```

