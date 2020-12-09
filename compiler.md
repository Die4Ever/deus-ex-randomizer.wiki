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
