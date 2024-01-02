### 英数字のランダムな文字列を生成する

```ps1
-join (65..90 + 97..122 + 48..57 | Get-Random -Count 16 | ForEach-Object { [char]$_ })
```
