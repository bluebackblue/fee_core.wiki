# Fee.Deleter
削除管理。

## 例

```cs
//宣言。
public abstract class xxxx : Fee.Deleter.DeleteItem_Base
{
	/** 削除。
	*/
	public void Delete()
	{
	}
}
```

```cs
//インスタンス作成。
Fee.Deleter.Deleter t_deleter = new Fee.Deleter.Deleter();

//管理されるインスタンス。
xxxx t_xxx = new xxxx();

//t_xxxを登録。
t_deleter.Register(t_xxx);

//登録されたインスタンスのDelete()を呼び出す。
t_deleter.DeleteAll();
```

