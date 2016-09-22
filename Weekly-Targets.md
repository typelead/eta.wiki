On this page, we'll list weekly targets for GHCVM. The hope is that we'll have new releases by Sunday evening every weekend to fix bugs and implement new features. The targets are listed in order of priority. 

## Monday, September 19, 2016 - Sunday, September 25, 2016
This week's targets are:
- [#35](../issues/35): Implement foreign exports
  - Future Impact: Foreign exporting will allow subclassing existing Java classes, a feature required in many frameworks, such as the Intellij Plugin framework.
- [#33](../issues/33): Document GHC vs GHCM on wiki
  - Future Impact: When people start using GHCVM they'll want to know what they don't have access as they did when using GHC.
- [#50](../issues/50): ghcvm-hackage
  - Future Impact: Allows GHCVM to be compatible with a large number of Hackage libraries at once without maintaining a separate package server or a lot of forked packages.

If you think any of the targets should be reprioritized or if you want to add one of your own, feel free to join us on [Gitter](https://gitter.im/rahulmutt/ghcvm) and discuss.