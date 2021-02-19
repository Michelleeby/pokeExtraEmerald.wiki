## Modify ['Nature Mints'](https://github.com/ghoulslash/pokeemerald/tree/mints) to Re-roll Personality Value

### Add Re-Roll Functionality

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

### Remove Hidden Nature Functionality







