# Buildbot and the test farm

## Brief introduction

How to maintain code integrity despite numerous modifications (including bug insertion) ?
This is addressed by maintaining a test suite, combining reference input files and corresponding output files,
against which all modifications of ABINIT are confronted, especially when a merge request in the trunk is issued.
For ABINIT, a test farm with about twenty "builders" spread on a dozen of different computers, is available
for running such test suite on different architecture and operating systems.

Buildbot is the software used to launch and analyze the automatic tests of ABINIT on the ETSF test farm. 

===== External links =====
  *  https://buildbot.net/ (the buildbot site)

===== Internal links =====

  * **Configurations**   
    *  [[bb:slaves|Slave matrix]]
    *  [[bb:builder|Builder matrix]]
    *  [[bb:addnotes|Additional notes]]
<html><!--    *  Useful Links (outdated)--></html>

  * **Operations**
     *   [[https://buildbot.abinit.org/waterfall?reload=100|The ABINIT waterfall on the ETSF test farm]].
     *   [[https://bbportal.abinit.org/#/status|Nightly builds Status]] ( <color #ed1c24>restricted access</color> )
 <html><!--    *   Testing a branch "on demand" on buda slave (disabled)  --></html>
