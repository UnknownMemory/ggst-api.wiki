```python
import GGST


api = GGST.API()
api.login("steam_username", "steam_password")

rcode = api.get_rcode()
print(rcode)
```