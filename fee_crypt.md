# Fee.Crypt
暗号。

## 例

```cs
//インスタンス作成。
Fee.Crypt.Config.LOG_ENABLE = false;
Fee.Crypt.Crypt.CreateInstance();
```

```cs
//パブリックキーで暗号化。
string t_public_key
byte[] t_plane_binary = new byte[15];
Fee.Crypt.Item t_crypt_item = Fee.Crypt.Crypt.GetInstance().RequestEncryptPublicKey(t_plane_binary,t_public_key);

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//暗号化中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_binary = t_crypt_item.GetResultBinary();
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```

```cs
//プライベートキーで複合化。
byte[] t_encrypt_binary;
string t_private_key;
Fee.Crypt.Item t_crypt_item = Fee.Crypt.Crypt.GetInstance().RequestDecryptPrivateKey(t_encrypt_binary,t_private_key);

if(t_crypt_item.IsBusy() == true){
	//暗号化中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_binary = t_crypt_item.GetResultBinary();
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```




