1. Work out the right way to pass data from sub-observables to the main-observable.  
    Currently, for example, heroShip$Fac is changing the game object in its observable execution content;  
    And the game.heroShip data is passed again to game object at Observable.combineLatest.
2. Add `sampleTime` at the end of `gameRun$Fac`;
3. Add `game._changedItem` property, to track which type of item changed.  
    For example `game._changedItem = {type: 'heroMissiles', index: 3}.  
    With this property, we can limit the calculations for test collisions (currently looping over all the flyingObjects, except the starts)