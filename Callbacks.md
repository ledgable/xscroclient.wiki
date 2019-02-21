# Callback functionality

XSCRO implements a "WATCHER" interface where an address is monitored (either on ERC20, DASH or Ledgable). When the interface is triggered, a callback is initiated to the designated URL with a payload containing the transaction.

The callback interface (example implementation shown below) can be viewed below (this implementation is shown in XSCRO/LEDGABLE format).

    @endpoint(1, False, True, None, "post", "^/callbackwatcher", "check watcher works")
    def callBackWatcher(self, postData=None, appVars=None, person=None):
    
        # code something here !!!
    
        return FunctionResponse(HTTP_OK, TYPE_JSON, {})

Similar endpoints can be developed using alternate languages.

When the endpoint is triggered, functionality may be programatically triggered - Note that since XSCRO is not stateful for transactions, it is required to verify if a transaction has been actioned previously.

The callback does not expect a return code (from the process) to succeed.

The POST method is dispatched with a JSON encoded data structure (similar to one shown below).

## Expected post-data resembles

    {"source": "erc20", "transactions": [{"date": 1519639511, "datetradable": 0, "info": "5158970:131", "ipaddress": null, "parenttoken": "0xE80A9aBF289549F5a0F1F6e56871aF88837ACEd5", "price": 0.0, "recipient": "0xE6CFA8A31EE0486cC5bDD2149909DFBAe91D02b2", "sender": "0xE80A9aBF289549F5a0F1F6e56871aF88837ACEd5", "symbol": "", "token": "0x67634ff1361033f6b987df7375d2b5241173469b74d5a66f54975444abca416b", "trader": null, "transactionid": "0x67634ff1361033f6b987df7375d2b5241173469b74d5a66f54975444abca416b", "volume": 1.695e-09}]}

The Source will be either "erc20", "ledgable" or "dash" (supported shortly).
