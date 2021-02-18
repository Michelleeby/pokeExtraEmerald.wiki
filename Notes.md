## Modify ['Nature Mints'](https://github.com/ghoulslash/pokeemerald/tree/mints) to Change Personality Value

### Goals

* Keep the Pokemon's 
  * gender, 
  * ability, 
  * and shininess constant.
* While changing the personality value directly to guarantee desired nature.

***

### Get Desired Nature with New Personality Value

Given that a Pokemon's personality value, `p`, relates to a Pokemon's nature, `n`, such that `p % TotalNatures = n`, the value of `n` can be predicted given that for some number, `x`, `p % TotalNatures = n` is equivalent to `px + n % TotalNatures = n`
