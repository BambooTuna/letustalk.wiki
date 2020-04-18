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

## メンター一覧
```bash
$ curl -X GET ${API_ENDPOINT}/mentor -i
```

## スケジュール
```bash
$ curl -X GET "${API_ENDPOINT}/account/:accountId/schedule?from=20200420000000&to=20200420030000"

$ curl -X POST ${API_ENDPOINT}/schedule/:scheduleId/reserve
```

## 参考文献
- [goのパッケージ構成](https://medium.com/@timakin/go%E3%81%AE%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E6%A7%8B%E6%88%90%E3%81%AE%E5%A4%B1%E6%95%97%E9%81%8D%E6%AD%B4%E3%81%A8%E7%8F%BE%E7%8A%B6%E7%A2%BA%E8%AA%8D-fc6a4369337)
- [GithubActions->GAEまでの手順](https://bambootuna.com/vue/341/)
- [VueでのPay.JP使用法](https://qiita.com/po3rin/items/9638eab0a6a70faca86e)
- [JSのテンプレートエンジン](https://dev.to/mungell/google-cloud-app-engine-environment-variables-5990)
- [Swaggerアノテーションの書き方](https://qiita.com/pei0804/items/3a0b481d1e47e5a72078)