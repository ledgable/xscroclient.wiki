# Minting a Coin

All transactions require a pool of tokens from which to transfer to recipients. The initial creation of this pool is known as "MINTING". It is possible to MINT tokens for different purposes however this is discussed at a later point.

To mint a new token, execute the following command (given that the prerequisites are satisfied and the service is running)

`curl -v -X put http://127.0.0.1:8080/api/<CHAINID>/mint/<INTTRANSID>/<VOLUME>/<RECIPIENT>/<PRICE>`

The response returned should be

`{"status": 1, "chainid": "<CHAINID>", "transactionid": "<TRANSID>"}`

So as an example

`curl -v -X put http://127.0.0.1:8080/api/1234/mint/9999/1000000/fred/0.0`

Will give 1,000,00 tokens to "Fred" with the cost at "0.0" for each token recording 9999 as the internal transactionid

The response returned will be

`{"status": 1, "chainid": "1234", "transactionid": "898989898"}`

To show open transactions

`curl -v -X get http://127.0.0.1:8080/api/<CHAINID>/open/transactions`

returns

`{"status": 1, "chainid": "<CHAINID>", "data": [{"$class": "7ecfc5c1acff4763b59e71379634ff5b", "$id": 1, "$time": <EPOCH>, "additional": "Token Minted", "id_parent": "0", "id_recipient": "<RECIPIENT>", "id_transaction": "<INTTRANSID>", "token_price": <PRICE>, "uid": "<TRANSID>", "volume": <VOLUME>}]}`

In the example

`curl -v -X get http://127.0.0.1:8080/api/1234/open/transactions`

will return a set of transactions

`{"status": 1, "chainid": "1234", "data": [{"$class": "7ecfc5c1acff4763b59e71379634ff5b", "$id": 1, "$time": 1549406596, "additional": "Token Minted", "id_parent": "0", "id_recipient": "Fred", "id_transaction": "9999", "token_price": 0.0, "uid": "898989898", "volume": 1000000.0}]}`

HOWEVER the transaction has not been committed to the account database

Calling the function

`curl -v -X get http://127.0.0.1:8080/api/<CHAINID>/balance/owner/<RECIPIENT>`

returns the balance

`{"status": 1, "ownerid": "<RECIPIENT>", "volume": <BALANCE>}`

In the example (at this point prior to acknowledgment)

`curl -v -X get http://127.0.0.1:8080/api/1234/balance/owner/fred`

Would return

`{"status": 1, "ownerid": "fred", "volume": 0}`

To acknowledge the transaction and commit this to the store

`curl -v -X get http://127.0.0.1:8080/api/<CHAINID>/ack/<TRANSID>/1`

returns

`{"status": 1, "chainid": "<CHAINID>", "transactionid": "<TRANSID>"}`

In the example

`curl -v -X get http://127.0.0.1:8080/api/1234/ack/898989898/1`

returns

`{"status": 1, "chainid": "1234", "transactionid": "898989898"}`

Calling the function for the balance (shown above) 

`curl -v -X get http://127.0.0.1:8080/api/1234/balance/owner/fred`

Would return

`{"status": 1, "ownerid": "fred", "volume": 1000000}`

In the example shown above, "fred" would be the business identifier since this is a minted token

Minting more coins will increase "freds" balance although they would be separate tokens

# Notes

Minting and confirming an action results in 2 transactions in the chain - The initial transaction and then the process of confirmation

An attempt to Mint, Transfer and then Ack the Mint will fail as the transfer looks at the balance of the origin coin. Since this is not committed, the coin technically has value 0 and the transfer will be declined on insufficient funds