## Modify ['Nature Mints'](https://github.com/ghoulslash/pokeemerald/tree/mints) to Re-roll Personality Value

### Remove Hidden Nature Functionality

#### 'include/constants/pokemon.h'

```diff
- #define MON_DATA_HIDDEN_NATURE     89
- #define HIDDEN_NATURE_NONE      26  // 25 natures. not 0xFF to conserve bits
```

#### 'include/pokemon.h'

##### struct PokemonSubstruct0

```diff
- u8 hiddenNature:5;  // 25 natures
```

#### 'src/pokemon.c'

##### void CreateBoxMon

```diff
- value = HIDDEN_NATURE_NONE;
- SetBoxMonData(boxMon, MON_DATA_HIDDEN_NATURE, &value);
```

##### u32 GetBoxMonData
```diff
- case MON_DATA_HIDDEN_NATURE:
-     retVal = substruct0->hiddenNature;
-     break;
```

##### void SetBoxMonData
```diff
- case MON_DATA_HIDDEN_NATURE:
-     SET8(substruct0->hiddenNature);
-     break;
```

##### u8 *UseStatIncreaseItem
```diff
- if (!checkHidden || GetMonData(mon, MON_DATA_HIDDEN_NATURE, 0) == HIDDEN_NATURE_NONE)
-     return GetNatureFromPersonality(GetMonData(mon, MON_DATA_PERSONALITY, 0));
- else
-     return GetMonData(mon, MON_DATA_HIDDEN_NATURE, 0);
+ return GetMonData(mon, MON_DATA_PERSONALITY, 0) % NUM_NATURES;
}
```



- 'src/battle_dome.c'
- 'src/battle_interface.c'
- 'src/field_specials.c'


### Add Re-Roll Functionality

Declare Re-Roll Personality function in 'party_menu.h'.
```c
u32 ReRoll_Personality(int nature, struct Pokemon *mon, u16 species)
```

Add to the include list of 'party_menu.c'

```c
#include "random.h"
#include "constants/pokemon.h"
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









