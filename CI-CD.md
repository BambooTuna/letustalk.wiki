## プラーベート環境変数
bashの簡易テンプレートエンジンを使用

### 事前準備
1. プラーベート環境変数を書き込んだファイルをエンコード
`$ base64 -i .env`

2. エンコード後の文字列をKey=`SecretEnv`でGithubActionsにセット
https://github.com/BambooTuna/letustalk/settings/secrets


### CIでやってること
3. プラーベート環境変数をデコードし環境変数にセット
```bash
$ echo ${SECRET_ENV} | base64 -d > ./.env
$ export $(cat .env | grep -v ^# | xargs)
```

4. 簡易テンプレートエンジンを使ってapp.ymlを生成
```bash
$ chmod +x ./extcat.sh
$ cat ./app.tpl.yml | ./extcat.sh > ./app.yml
```

## 簡易テンプレートエンジン(extcat.sh)
```bash
#!/bin/bash
bash <<< "cat <<< "\""$(cat $@)"\"""
```