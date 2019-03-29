# Fee.Directory
ディレクトリ。

## 例

```cs
//インスタンス作成。
Fee.Directory.Item t_item = Fee.Directory.Directory.GetDirectoryItem(Application.dataPath);

//直下のディレクトリ名を列挙。
List<Fee.Directory.Item> t_directory_list = t_item.GetDirectoryList();
for(int ii=0;ii<t_directory_list.Count;ii++){
	t_directory_list[ii].GetName();
}

//直下のファイル名を列挙。
List<Fee.Directory.Item> t_file_list = t_item_root_fee.GetFileList();
for(int ii=0;ii<t_file_list.Count;ii++){
	t_file_list[ii].GetName();
}
```

