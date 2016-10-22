Welcome to RxJS-Space-Shooting!  
[RxJS Manual][]  
[Video Tutorial for This Repo][]  
[Demo][]  

!!!  
In most of the observable execution details of this project, there are mutating operations on the source data.  
That is not good practice and difficult to test.
Will try to find a way to fix this (for example, using ImmutableJS.  
!!!

To follow along the tutorial, please:
   1. `git clone` the repo to your local machine.
   2. `npm install` the dependencies.
   3. to only view the finished codes for a certain chapter, run `git checkout --force <chapter name>`.  
    For example, `git checkout --force 00-init`, this will show you the finished codes for project initialization.  
    And to return to the latest commit, you may run `git checkout --force master`.  
    <strong>Warning</strong>: If you write some codes after checking-out a chapter with above command, your work will not be saved, even if you commit your work.  
    For available chapter names, see [Chapters][] at the bottom of this page.  
    Or run `git log --oneline --decorate` on master branch to see all the commits and tags (chapter names).  
   4. to compare different chapter codes, after `git checkout` a later chapter, run `git reset --soft <earlier chapter>`, and see the difference in the Git tab of VS Code.  
    For example, after `git checkout --force 02-folder-structure`, run `git reset --soft 01-game-in-one-file`.
   5. in order to write your own code, please create a new repo by:  
    5.1. fork the [rxjs-typescript-starter][] repo to your github account.  
    5.2. `git clone`  
    5.3. `npm install`  
    5.4. copy codes from RxJS-Space-Shooting and write your codes and make commits.  
  
<a name="chapters"></a>
Chapters:
* 00-init
* 01-game-in-one-file
* 02-folder-structure
* 03-stars-field
* 04-hero-ship-flying
* 05-hero-ship-firing
* 06-enemy-ships-flying
* 07-enemy-ships-firing
* 08-game._subscriptions
* 09-collisions-scores-gameOver
* 10-two-simple-tests

[Chapters]: #chapters
[RxJS Manual]: http://reactivex.io/rxjs/manual/overview.html
[Video Tutorial for This Repo]: https://www.youtube.com/channel/UCFUiq8mVRXTPPaoIvfsV5ow/playlists
[Demo]: https://rxjs-space.github.io/rxjs-space-shooting/rxss.html
[rxjs-typescript-starter]: https://github.com/rxjs-space/rxjs-typescript-starter