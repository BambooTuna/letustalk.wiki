## フロントURL
https://letustalk.appspot.com/

## バックエンドURL
https://letustalk.appspot.com/v1

## 請求の手動追加
```bash
$ export API_ENDPOINT=localhost:8080/v1
$ export API_ENDPOINT=https://letustalk.appspot.com/v1

$ curl -X POST -H "Content-Type: application/json" -d '{"amount":1000}' ${API_ENDPOINT}/invoice -i
{"invoiceId":"f0c28384-3aa4-3f87-9fba-66a0aa62c504","amount":1000,"paid":false}

$ export INVOICE_ID=f0c28384-3aa4-3f87-9fba-66a0aa62c504
```
支払い時は`invoiceId`を使用する

## 決済のテスト
- 動作確認ページ: https://letustalk.appspot.com/payment/test/:invoiceId
- カード番号: `4242 4242 4242 4242`
- その他: 適当

## 請求状況取得
```bash
$ curl -X GET ${API_ENDPOINT}/invoice/${INVOICE_ID} -i
{"invoiceId":"f0c28384-3aa4-3f87-9fba-66a0aa62c504","amount":1000,"paid":true}
```

## 参考文献
[GithubActions->GAEまでの手順](https://bambootuna.com/vue/341/)