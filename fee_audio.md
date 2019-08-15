# Fee.Audio
オーディオ。

## 例

```cs
//インスタンス作成。
Fee.Audio.Config.LOG_ENABLE = true;
Fee.Audio.Audio.CreateInstance();
```

```cs
//マスター音量設定。
Fee.Audio.Audio.GetInstance().SetMasterVolume(0.8f);

//ＢＧＭ音量設定。
Fee.Audio.Audio.GetInstance().SetBgmVolume(0.8f);

//ＳＥ音量設定。
Fee.Audio.Audio.GetInstance().SetSeVolume(0.8f);
```

```cs
//ＢＧＭロード。
{
	Fee.Audio.Pack_AudioClip t_pack_audioclip = t_prefab.GetComponent<Fee.Audio.Pack_AudioClip>();
	if(t_pack_audioclip != null){
		Fee.Audio.Audio.GetInstance().LoadBgm(t_pack_audioclip);
	}
}

//ＢＧＭアンロード。
{
	Fee.Audio.Audio.GetInstance().UnLoadBgm();
}

//ＳＥロード。
{
	long const SE_ID = 0x00000001;
	t_pack_audioclip = t_prefab.GetComponent<Fee.Audio.Pack_AudioClip>();
	if(t_pack_audioclip != null){
		Fee.Audio.Audio.GetInstance().LoadSe(t_pack_audioclip ,SE_ID);
	}
}

//ＳＥアンロード。
{
	long const SE_ID = 0x00000001;
	Fee.Audio.Audio.GetInstance().UnLoadSe(SE_ID);
}
```

```cs
//ＢＧＭ再生。
{
	//ＢＧＭの0番目を再生。
	Fee.Audio.Audio.GetInstance().PlayBgm(0);
}

//ＳＥ再生。
{
	//SE_IDの0番目を再生。
	long const SE_ID = 0x00000001;
	Fee.Audio.Audio.GetInstance().PlaySe(SE_ID,0);
}
```

