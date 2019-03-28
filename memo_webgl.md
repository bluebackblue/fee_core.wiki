# WebGL対応メモ

## 日本語入力、文字列のコピー＆ペースト対応

* 例
```cs
//プロンプトを開く。
string t_result_text = Fee.Platform.OpenPrompt("タイトル名","初期表示文字列")
```

* 問題点
ダイアログを閉じるまでゲームフレームが完全停止する。

## 新しいページでＵＲＬを開く対応

* 例
```cs
//ＵＲＬを開く。
Fee.Platform.OpenUrl("https://****");
```

* 問題点
特になし

## ローカルファイルセーブの即時適応

* 例
```
//バイナリデータをローカルセーブ。
byte[] t_binary = new byte[1024];
Fee.File.Item t_savefile_item = Fee.File.File.GetInstance().RequestLoadLocalBinaryFile("filename",t_binary);
```

* 問題点
特になし

## パッド対応

* 例
```
//PS4パッド。UnityEditor、StandAloneWindows。
Fee.Input.Pad.GetInstance().SetPadType(Fee.Input.Pad.PadType.Type0);

//Xbox Oneパッド。UnityEditor、StandAloneWindows。
Fee.Input.Pad.GetInstance().SetPadType(Fee.Input.Pad.PadType.Type1);

//WebGLの時はType1を使用。
Fee.Input.Pad.GetInstance().SetPadType(Fee.Input.Pad.PadType.Type1);
```

