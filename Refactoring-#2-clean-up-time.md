_Sunday 15 March 2015_
* Looking at [to be marked version 2.0.0](https://github.com/BBK-PiJ-2014-66/cw4/tree/2.0.0) the handling of time is muddled
* In `ContactManagerPlus` interface have added methods:
  * [void setPretendNow(Calendar pretendNow)](https://github.com/BBK-PiJ-2014-66/cw4/blob/2.0.0/src/ContactManagerPlus.java#L25)
  * [Calendar getPretendNow()](https://github.com/BBK-PiJ-2014-66/cw4/blob/2.0.0/src/ContactManagerPlus.java#L33)
* _Thursday 19 March: carry on ..._
* These two methods are about JUnit testing and should not be exposed in the Interface for normal use.
* The implementation `ContactManagerImpl` has a  class variable [Calendar pretendNow](https://github.com/BBK-PiJ-2014-66/cw4/blob/2.0.0/src/ContactManagerImpl.java#L46).
  This is particularly problematic as Serialization is used to store the state for
  run to run. So this `pretendNow` variable is currently included in the state. Not a good idea
  there is no need for it to be stored. *So need to get rid of `pretendNow` as a class variable*.
* `ContactManagerImpl` has methods:
 * public [setPretendNow](https://github.com/BBK-PiJ-2014-66/cw4/blob/2.0.0/src/ContactManagerImpl.java#L456) from interface `ContactManagerPlus`
 * public [getPretendNow](https://github.com/BBK-PiJ-2014-66/cw4/blob/2.0.0/src/ContactManagerImpl.java#L464) from interface `ContactManagerPlus`
 * private [checkDateIsFuture(date)](https://github.com/BBK-PiJ-2014-66/cw4/blob/2.0.0/src/ContactManagerImpl.java#L481)
* In addition have Uninstantiable class [CalendarUtils](somelink) with a single static method:
 * [public static boolean sameDate(Calendar,Calendar)](somelink)

## Conclusion
* have Calendar/Date stuff mixed into ContactManager and getting into the save-state-file
* should separate it out into a package of its own.
* Q: what to call it? `timetools` seems a nice name. But need to think about package namespace issue? See 
[[Refactoring #3 package namespace, api version and since|Refactoring #3 package namespace]]
* The time offset  stuff could usefully go into a singleton object using the enum syntax as this comes up
with nicely readable code call it `NowOrPretend` with a single instance `TIME`