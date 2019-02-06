# Discussion Points

The XSCRO service requires a positive acknowledgment prior to any transaction accounting change

## Rationale

During the testing of the service, it became evident that there exists the possibility or need for a process that confirms that transactions committed are in-fact 'validated' (either via an internal process or 3rd party etc) - This is done using an ACK (with CODE 1) - A negative ACK (with CODE 9) is provided to terminate the transaction

If an ACK is not received within 7 days, the transaction is automatically discarded

