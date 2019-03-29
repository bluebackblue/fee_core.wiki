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

