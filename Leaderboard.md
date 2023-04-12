Here's the formula for calculating the scores inside the `_ScoreRun` function https://github.com/Die4Ever/deus-ex-randomizer/blob/master/DXRModules/DeusEx/Classes/DXRStats.uc#L539-L554

Note that `time` and `time_without_menus` are measured in tenths of a second. So 1 hour is 36,000 units, if that's menu time then that means 3600 points lost, if it's in-game time then that means 7200 points lost.