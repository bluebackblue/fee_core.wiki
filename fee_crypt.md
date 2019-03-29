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
string t_public_key;
byte[] t_plane_binary;
Fee.Crypt.Item t_crypt_item = Fee.Crypt.Crypt.GetInstance().RequestEncryptPublicKey(t_plane_binary,t_public_key);

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//暗号化中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_encrypt_binary = t_crypt_item.GetResultBinary();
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

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//複合化中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_plane_binary = t_crypt_item.GetResultBinary();
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```

```cs
//パスワードで暗号化。
byte[] t_plane_binary;
string t_pass;
string t_salt;
Fee.Crypt.Item t_crypt_item = Fee.Crypt.Crypt.GetInstance().RequestEncryptPass(t_plane_binary,t_pass,t_salt);

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//暗号化中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_encrypt_binary = t_crypt_item.GetResultBinary();
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```

```cs
//パスワードで複合化。
byte[] t_encrypt_binary;
string t_pass;
string t_salt;
Fee.Crypt.Item t_crypt_item = Fee.Crypt.Crypt.GetInstance().RequestDecryptPass(t_encrypt_binary,t_pass,t_salt);

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//複合化中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_plane_binary = t_crypt_item.GetResultBinary();
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```

```cs
//証明書作成開始。
byte[] t_plane_binary;
string t_private_key;
Fee.Crypt.Item t_crypt_item = Fee.Crypt.Crypt.GetInstance().RequestCreateSignaturePrivateKey(t_plane_binary,t_private_key);

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//作成中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.Binary){
		//成功。
		byte[] t_signature_binary = t_crypt_item.GetResultBinary();
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```

```
//証明書検証開始。
byte[] t_plane_binary;
byte[] t_signature_binary;
string t_public_key;
Fee.Crypt.Item t_crypt_item =  Fee.Crypt.Crypt.GetInstance().RequestVerifySignaturePublicKey(t_plane_binary,t_signature_binary,t_public_key);

//完了待ちループ。
if(t_crypt_item.IsBusy() == true){
	//検証中。
}else{
	if(t_crypt_item.GetResultType() == Fee.Crypt.Item.ResultType.VerifySuccess){
		//成功。
		t_crypt_item = null;
	}else{
		//失敗。
		t_crypt_item = null;
	}
}
```

