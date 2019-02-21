# Callback functionality

`@endpoint(1, False, True, None, "post", "^/watchtest", "check watcher works")`
`def checkWatcher(self, postData=None, appVars=None, person=None):`
``
`# code something here !!!`
``
`return FunctionResponse(HTTP_OK, TYPE_JSON, {})`


# Expected post-data resembles

`{"source": "erc20", "transactions": [{"date": 1519639511, "datetradable": 0, "info": "5158970:131", "ipaddress": null, "parenttoken": "0xE80A9aBF289549F5a0F1F6e56871aF88837ACEd5", "price": 0.0, "recipient": "0xE6CFA8A31EE0486cC5bDD2149909DFBAe91D02b2", "sender": "0xE80A9aBF289549F5a0F1F6e56871aF88837ACEd5", "symbol": "", "token": "0x67634ff1361033f6b987df7375d2b5241173469b74d5a66f54975444abca416b", "trader": null, "transactionid": "0x67634ff1361033f6b987df7375d2b5241173469b74d5a66f54975444abca416b", "volume": 1.695e-09}]}`

