# Transferring a Coin

To move a coin from one to another, a simple interface is used

Note that all processes described do not include mechanisms to control the process of ownership and permissions to enact the operation

To transfer a coin, you require a source coin id

`curl -v -X put http://127.0.0.1:8080/api/<CHAINID>/buy/<ORIGINTOKEN>/<TRANSID>/<VOLUME>/<RECIPIENTID>/<PRICE>`

returns

`{"status": 1, "token": "<TOKEN>"}`

In the example

`curl -v -X get http://127.0.0.1:8080/api/1234/buy/anewtoken/4567/10.0/sam/0.0`

returns

`{"status": 1, "token": "achildtoken"}`

Note transferring (or buying) a token with recipient 0 is equivalent to destroying the number of tokens (defined by volume)