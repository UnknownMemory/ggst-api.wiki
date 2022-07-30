# Auth

> **GGST.login**(account_id, account_id_hex, platform)

_Return a token and the informations about the player. (Login isn't required to use other functions if you know your Strive ID)._

**Parameters**
* **account_id** (str) Steam ID or PSN ID ([PSNAWP](https://github.com/isFakeAccount/psnawp) can be used to retrieve your ID) in decimal.
* **account_id_hex** (str) Steam ID or PSN ID in hexadecimal.
* **platform** (str) The platform of the player. The platform should be either `'pc'` or `'playstation'`.

***

# API

> class **GGST.API**

**Attributes**

* **player_id** (str)
* **platform** (str)
* **token** (str)

***

> **get_rcode**()

_Return the R-Code (Characters level, Badges...) of a player._

***

> **get_matches_stats**(character='All')

_Return the matches stats (Total matches, wins, perfect rounds...) of a character._

**Parameters**
* **character** (str) Character name (See the _Characters_ section for the valid strings). The default is `'All'`.

***

> **get_skills_stats**(character='All')

_Return the skills stats (Total attack, defense, technique...) of a character._

**Parameters**
* **character** (str) Character name (See the _Characters_ section for the valid strings). The default is `'All'`.

# Characters
* `'All'` _All characters_
* `'Sol'`
* `'Ky'`
* `'May'`
* `'Axl'`
* `'Chipp'`
* `'Potemkin'`
* `'Faust'`
* `'Millia'`
* `'Zato'`
* `'Ram'`
* `'Leo'`
* `'Nago'`
* `'Giovanna'`
* `'Anji'`
* `'I-No'`
* `'Goldlewis'`
* `'Happy-Chaos'`
* `'Baiken'`
* `'Testament'`