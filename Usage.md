```python
import GGST


player, platform, token = GGST.login("my_account_id", "my_account_id_hex", "my_platform")
api = GGST.API(player, platform, token)

rcode = api.get_rcode()
print(rcode)
```
If you know your Player ID you can use the api just like so:
```python
import GGST


api = GGST.API("player_id", "my_platform")

rcode = api.get_rcode()
print(rcode)
```