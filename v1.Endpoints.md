# XSCRO DLTA Endpoints

The Data node exposes the following endpoints available at the service address

An example - to check chain "1234" is accessible on the system running at 127.0.0.1:8080

`curl -v -X get http://127.0.0.1:8080/api/1234/check`

# Endpoints

`[GET] /api/<chainid>/check`

Check access to chain

`[GET] /api/<chainid>/enumerate/<tokenid>`

Enumerate the path to a token

`[PUT] /api/<chainid>/mint/<transid>/<volume>/<recipientid>/<price>`

Create a new token – Effectively creating the token from ether (or sender “0”)

`[GET] /api/<chainid>/buy/<tokenid>/<transid>/<volume>/<recipientid>/<price>`

“Purchase” a coin – the origin uses a token already defined (as a result there is no requirement to specify the sender). Price enables for account auditing

`[GET] /api/<chainid>/destroy/<tokenid>/<transid>/<volume>`

Destroy a token effectively transferring the token to the ether (destination recipient “0”)

`[GET] /api/<chainid>/children/<tokenid>`

Get tokens where the origin is tokenid

`[GET] /api/<chainid>/list/<mode>/<argid>`

`[GET] /api/<chainid>/open/transactions`

Get all transactions where no acknowledgement has been received within the last 7 days

`[GET] /api/<chainid>/ack/<transactionid>/<code>`
Ack transaction with code – If code = 1, the transaction is confirmed – If 9, the transaction is voided 

`[GET] /api/<chainid>/balance/<mode>/<argid>`