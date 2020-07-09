Welcome to the deus-ex-randomizer wiki!

# Key Randomization

If we look at the DuClare Chateau, we see the key is supposed to be on the 2nd floor, and the door goes down from the kitchen
![](https://i.imgur.com/6KOyqwA.png)

If we just make sure to put the key closer to the player's starting position than the door is, it looks like this
![](https://i.imgur.com/XuFYg9v.png)
This has a couple problems. As you can see, the key could easily be placed into the wine cellar, where the player would be unable to get it. Also, this means that key randomization depends on how the player first enters the level, which matters for areas that have multiple entrances, and that could affect a competitive race.

Here is a smarter method. We make sure we place the key closer to the original key's position than to the door.
![](https://i.imgur.com/U1WuJKT.png)
This no longer relies on the player's starting position, but it still allows some key locations in the cellar that shouldn't be allowed.

Here is the "Smart" method used in v1.0
![](https://i.imgur.com/2Pb6E4R.png)
Here we calculate the distance on each axis independently. So we make sure that the key ends up closer to the original position than to the door, not the overall distance, but the X-distance, Y-distance, and Z-distance.

The code for it basically looks like this
```
function vector AbsEach(vector v)
{
    v.X = abs(v.X);
    v.Y = abs(v.Y);
    v.Z = abs(v.Z);
    return v;
}
function bool AnyGreater(vector a, vector b)
{
    return a.X > b.X || a.Y > b.Y || a.Z > b.Z;
}

//some loops...
            distkey = AbsEach(actor.Location - key.Location);
            distdoor = AbsEach(actor.Location - doorloc);
            if ( AnyGreater( distkey, distdoor ) ) continue;
            else Swap(actor, key);
```