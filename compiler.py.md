use the `injects` or `merges` keyword

in my repo folder I have BalancePS40.uc, which starts with this
```
class BalancePS40 injects WeaponHideAGun;
```

this tells the compiler to create these in the output folder

`WeaponHideAGunBase.uc`
```
// === was WeaponHideAGun ===
class WeaponHideAGunBase extends DeusExWeapon;
```
and
`WeaponHideAGun.uc`
```
// === was BalancePS40 ===
class WeaponHideAGun extends WeaponHideAGunBase;
```

the merges keyword appends your code to the original file, any functions you overwrite will have the original function renamed to have an underscore in the front, for example the game requires `DeusExPlayer` to inherit directly from `PlayerPawnExt` so we can't use `injects` for it, we instead use `merges`

from my repo folder `Player.uc`
```
class DXRPlayer merges DeusExPlayer;

function bool AddInventory( inventory NewItem )
{
    local DXRBannedItems ban_items;

    foreach AllActors(class'DXRBannedItems', ban_items) {
        if ( ban_items.ban(self, NewItem) ) return true;
    }
    return _AddInventory(NewItem);
}
```

this results in the original `AddInventory` function in `DeusExPlayer` to be renamed to `_AddInventory`, you can see my code calling that function, and then the compiler adds this to the bottom of the `DeusExPlayer.uc` file
```
// === merged from DXRPlayer

/* class DXRPlayer merges DeusExPlayer; */

function bool AddInventory( inventory NewItem )
{
    local DXRBannedItems ban_items;

    foreach AllActors(class'DXRBannedItems', ban_items) {
        if ( ban_items.ban(self, NewItem) ) return true;
    }
    return _AddInventory(NewItem);
}
```

You can see another example of `merges` by looking at `LevelInfo.uc` in this repo.