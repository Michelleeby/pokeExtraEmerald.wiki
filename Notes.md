## Modify ['Nature Mints'](https://github.com/ghoulslash/pokeemerald/tree/mints) to Re-roll Personality Value

### Remove Hidden Nature Functionality

'include/constants/pokemon.h'

```diff
- #define MON_DATA_HIDDEN_NATURE     89
- #define HIDDEN_NATURE_NONE      26  // 25 natures. not 0xFF to conserve bits
```

'include/pokemon.h'

```diff
- u8 hiddenNature:5;  // 25 natures
```
```diff
- u8 GetNature(struct Pokemon *mon, bool32 checkHidden);
+ u8 GetNature(struct Pokemon *mon);
```



### Add Re-Roll Functionality

Add to the include list of 'party_menu.c'

```c
#include "random.h"
#include "constants/pokemon.h"
```

Declare Re-Roll Personality function in 'party_menu.h'.
```c
u32 ReRoll_Personality(int nature, struct Pokemon *mon, u16 species)
```

Add Re-Roll Personality Function to 'party_menu.c'.

```c

u32 ReRoll_Personality(int nature, struct Pokemon *mon, u16 species)
{
   u32 otId = GetMonData(mon, MON_DATA_OT_ID);
   bool8 shininess = IsMonShiny(mon);
   u8 gender = GetMonGender(mon);
   u32 shinyValue;
   u32 p;

   if (shininess) {
        do
        {
            p = Random32();
            shinyValue = HIHALF(otId) ^ LOHALF(otId) ^ HIHALF(p) ^ LOHALF(p);
        } while ( (nature != GetNatureFromPersonality(p)) 
               || (gender != GetGenderFromSpeciesAndPersonality(species, p)) 
               || (shinyValue >= SHINY_ODDS)  );
   } else {
        do
        {
            p = Random32();
        } while ( (nature != GetNatureFromPersonality(p)) 
               || (gender != GetGenderFromSpeciesAndPersonality(species, p)));
   }

    return p;
}
```









