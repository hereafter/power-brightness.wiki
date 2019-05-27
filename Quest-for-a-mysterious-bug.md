Many users are facing "Notification Icon" not visible in notification area after launch.
You could see it in app reviews and it is reported here

[https://github.com/hereafter/power-brightness/issues/1](Issue #1)https://github.com/hereafter/power-brightness/issues/1

This puzzles me a lot, because I've tested on all of my machines, and I am not able to reproduce this issue.
And I have been suspect it is 3rd party application interference, or system issue. 
But it turns out to be my fault.

I have been monitoring error reports collected by Windows Error Reporting.

![](https://github.com/hereafter/power-brightness/blob/master/issues/crashes.png)
 
The 60 unknown crashes are from those with privacy setting turned on to not share detailed information.
But there is one 

![](https://github.com/hereafter/power-brightness/blob/master/issues/memory.png)

With this information I am able to locate the code,
and here is the fix 

![](https://github.com/hereafter/power-brightness/blob/master/issues/fix.png)

It happens when there are multiple display adapters , and one of them does not have any monitor connected.

So one more bug down,
and as you see, sharing error reports do help small indie developers



