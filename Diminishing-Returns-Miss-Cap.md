In the original 3.3.5 version of RatingBuster, the cap on Miss was only extensively tested for Warriors, and was assumed to be equal for all other classes.<sup>[1](#1)</sup>

Since the format of the tests involves pushing regular hits off of the attack table, it requires a large amount of avoidance gear, but is in theory doable for all tank specializations.

With the template characters and gear available on the WOTLK Classic PTR, I replicated Whitetooth's series of tests with a level 80 Orc Death Knight.

### Test 1
**Goal**: Is Dodge Rating still bugged, providing its full undiminished value in addition to its diminished value?<sup>[2](#2)</sup>  
**Method**: Equipped only the basic tank gear provided on template characters, replicating the stats used in Magey/Char's test and not aiming for any caps. Record hits from level 2 mobs. 
| Stat           | Value |
|----------------|-------|
| Defense Rating | 535   |
| Agility        | 109   |
| Dodge Rating   | 120   |
| Parry Rating   | 328   |

**Results**: In 22819 hits, I observed the same ~2.65% discrepancy in Dodge Chance from Dodge Rating observed by Magey and Char.
| Attack Table | Expected | Actual |
|--------------|----------|--------|
| Miss         | 24.12%   | 23.77% |
| Dodge        | 27.29%   | 30.01% |
| Parry        | 30.22%   | 30.57% |
| Hit          | 18.37%   | 15.65% |


***
<a name="1">1</a>: https://web.archive.org/web/20100210040633/http://elitistjerks.com/f31/t29453-combat_ratings_level_80_a/p14/#post1053037  
<a name="2">2</a>: https://github.com/magey/wotlk-warrior/issues/17