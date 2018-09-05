1. build new-account bin
```bash
curl http://jungle.cryptolions.io:18888/v1/chain/abi_json_to_bin -d '
{
  "code" : "eosio",
  "action" : "newaccount",
  "args" : {
    "creator" : "shijiebanggg",
    "name" : "womenshi1111",
    "owner" : {
      "accounts" : [ ],
      "keys" : [ {
        "key" : "EOS7XP7Ks7j68Uh64HGTEeiaMsgAgKcuZbYAAf86SoPLBpxcBX5it",
        "weight" : 1
      } ],
      "threshold" : 1,
      "waits" : [ ]
    },
    "active" : {
      "accounts" : [ ],
      "keys" : [ {
        "key" : "EOS7XP7Ks7j68Uh64HGTEeiaMsgAgKcuZbYAAf86SoPLBpxcBX5it",
        "weight" : 1
      } ],
      "threshold" : 1,
      "waits" : [ ]
    }
  }
}
'

{"binargs":"c0189be628f75cc3104208aee1a924e5010000000100035b2928ff59b870a920ac079a1aad574014abffc6db9572ece7d1f9f16e334bee01000000010000000100035b2928ff59b870a920ac079a1aad574014abffc6db9572ece7d1f9f16e334bee01000000"}
```
