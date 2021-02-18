## Modify ['Nature Mints'](https://github.com/ghoulslash/pokeemerald/tree/mints) to Change Personality Value

### Goals

* Keep the Pokemon's 
  * gender, 
  * ability, 
  * and shininess constant.
* While changing the personality value directly to guarantee desired nature.

***

### Get Desired Nature with New Personality Value

Suppose `T` equals the total number of natures, and that a Pokemon's nature, `n`, is an integer between `[0, T)`. Given that a Pokemon's nature is linked to its personality `p`, such that `p % T` yields `n`, to find a value of `p` for a given `n`, where `p > T`, then `pT + n` is a personality value that yields nature `n`, or rather `(pT + n) % T = n`.



