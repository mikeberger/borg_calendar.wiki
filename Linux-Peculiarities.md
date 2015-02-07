There are a few areas where Java has some rough edges on Linux. I'll keep a running list here so folks don't waste time trying to track them down:

 

* Some text labels are truncated. They only partly appear and end with "...". No matter how the UI is resized, the labels stubbornly refuse to appear. 

This is almost certainly due to bad font metrics. Some of the fonts on linux don't report their size correctly. The solution is to try other fonts until the problem goes away. I use FreeSans and it seems to work perfectly.

08/27/11 - I found that OpenJDK fails to calculate font metrics properly, but Sun Java is fine. The fix to the many font related issues is to use Sun Java.

* The Week View is very sluggish when the option to Draw Gradient boxes is on. It is more apparent on older machines and depends on the graphics adapter.

 

There is no work around for this besides turning off the option. It seems that the Java/Swing graphics code is less optimized on Linux and has trouble drawing the gradient boxes quickly enough. Windows users will not see this issue.

* There are Graphics glitches, especially when scrolling tables or using the task tree. Text is garbled and overwritten. Opening and closing the window fixes it temporarily.

Some of the graphics drivers are simply buggy on linux. The Nvidia drivers seem to have problems with Java/Swing graphics. Other graphics adapters work perfectly on Linux. This issue is specific to particular graphics adapters and there is no fix.

* The installer does not properly set up menu and desktop shortcuts on Linux.

This is a known problem with the third-party installer that Borg uses:  http://sourceforge.net/tracker/?func=detail&aid=3118450&group_id=93422&atid=604254

* There is no sound when reminders pop up.

The Sun version of Java has problems with some of the sound servers on Linux. If you are using the sun JRE on linux and have problems, you can switch to the open-jdk version of java and see if the problems go away. Open-jdk has better support for linux sound.

* BORG uses huge amounts of memory on Linux.

I'm not sure why the JVM decides to grab lots of memory on some systems. It may get all excited about large amounts of memory on the newer machines and decides to grab 200-300MB of it? I don't know. This is not really a problem, but if you don't like it, you can run Borg with various options to tell Java to behave.

For example:  java -Xmx128m -XX:MinHeapFreeRatio=10 -XX:MaxHeapFreeRatio=20 -Xms24m -jar borg.jar

That should keep BORG limited to 128MB or less and should get the JVM to do more frequent garbage collection.

* BORG Crashes with Open-JDK. Pulse Audio Runtime exception appears in .borg.err

 There is a bug in pulse-java.jar that is part of open-jdk. It causes BORG to lock up when playing the pop up reminder sound (randomly). I downloaded the open-jdk source and made a bootleg copy of pulse-java.jar that fixes this. Send email to i_flem@users.sourceforge.net if you want  a copy. Otherwise, you can turn off sound or switch to the sun-jdk and see if sound works for you with the sun-jdk.

10/3/11 - It looks like version 6b23 of openjdk fixes this issue. 

* Printing is all messed up. Printouts are missing most of the text and are drawn improperly.

See Item 1 above. The font metrics are used to calculate many of the drawing parameters when printing. Switch from OpenJDK to Sun Java to fix this.