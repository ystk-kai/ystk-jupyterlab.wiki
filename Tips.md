## jq

Python カーネルのセルに JSON を定義して `jq` で参照する方法。

```bash
%%file /tmp/filename.json
{
  "KEY": "VALUE"
}
```

```bash
!cat /tmp/filename.json | jq -r .KEY
# VALUE が表示される
```

## GitHub CLI

### 認証方法

Terminal から以下のコマンドを実行する。

```bash
gh auth login
```

Python カーネルで認証するにはパーソナルトークンが必要。

```bash
# パーソナルトークンで認証
# https://github.com/settings/tokens
!gh auth login --with-token <<< "PERSONAL_ACCESS_TOKEN"
```
