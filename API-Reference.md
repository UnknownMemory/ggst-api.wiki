# API

> class **GGST.API**

**Attributes**

* **host** (str)
* **token** (str)
* **token** (str)
* **currentUser** (str)
* **platform** (str)

***

> **login**(accountID, accountIDHex, platform='pc')

_Return a token and the informations about the player. (Login isn't required to use other functions if you know your Strive ID)._

**Parameters**
* **accountID** (str) Steam ID or PSN ID ([PSNAWP](https://github.com/isFakeAccount/psnawp) can be used to retrieve your ID) in decimal.
* **accountIDHex** (str) Steam ID or PSN ID in hexadecimal.
* **platform** (str) The platform of the player. The platform should be either `'pc'` or `'playstation'`. The default is `'pc'`.

***

> **get_rcode**(playerID, platform='pc')

_Return the R-Code (Characters level, Badges...) of a player._

**Parameters**
* **playerID** (str) Guilty Strive ID of a player.
* **platform** (str) The platform of the player. The platform should be either `'pc'` or `'playstation'`. The default is `'pc'`.

***

> **get_matches_stats**(playerID, character='All', platform='pc')

_Return the matches stats (Total matches, wins, perfect rounds...) of a character._

**Parameters**
* **playerID** (str) Guilty Strive ID of a player.
* **character** (str) Character name (See the _Characters_ section for the valid strings). The default is `'All'`.
* **platform** (str) The platform of the player. The platform should be either `'pc'` or `'playstation'`. The default is `'pc'`.

***

> **get_skills_stats**(playerID, character='All', platform='pc')

_Return the skills stats (Total attack, defense, technique...) of a character._

**Parameters**
* **playerID** (str) Guilty Strive ID of a player.
* **character** (str) Character name (See the _Characters_ section for the valid strings). The default is `'All'`.
* **platform** (str) The platform of the player. The platform should be either `'pc'` or `'playstation'`. The default is `'pc'`.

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