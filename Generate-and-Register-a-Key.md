
To create a working setup, you need to execute the following steps:

1. generate a key
2. register the key
3. read the key balance


## Generating a Key

Install the cosign-cli as described here. then run this `generate` command:
```
cosign$ generate
```

A secret seed will be generated and displayed as mnemonic. Example:
```
Your mnemonic is:

 ***** ***** ******* ***** ******* **** ******* ****** ****** ****** ******* *****

confirm to remove from screen:
```
Make sure to note the mnemonic. The mnemonic will be removed from the terminal history after you press a key and will be lost after restart of the CLI.

## Register Key

Now that you have generated a key in the previous step, continue to register it with this command:
```
cosign$ register your@email.com

Email verification requested. A crypto-fulfillment will be sent to you.
```

You will receive an email similar to this one:
```
Dear customer, 

We have received a request to authorize this email address for Cosign.io. If you requested this verification, please return the following crypto fulfillment: 

cf:0:RoFF18igQ7msaEjUKU21zw
```

Note the line starting with **cf:0:**. This is a crypto-fulfillment. Return it to the cli by tiping:
```
cosign$ confirm cf:0:RoFF18igQ7msaEjUKU21zw
```

To verify that setup was successful, type:
```
cosign$ info
```

You should receive status information of your registered key:
```
cosign-id: 0092a8ff
balance: 0.0
email: your@email.com
```

You can top-up your balance by [claiming a voucher](Claim-a-Voucher).