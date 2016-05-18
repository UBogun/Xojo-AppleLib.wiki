Welcome to the OSXLib wiki!

OSXLib is a free Xojo library for enhancing the features of Xojo OS X projects.
It is the sister of iOSLib and as such strives to be compatible with it in many terms. It follows iOSLib’s naming scheme: Everything that rebuilds an Apple Class starts with "Apple" in its name, ignoring "NS" or "UI" – so a UIColor is an AppleColor on iOSLib and a NSColor is an AppleColor in OSXLib too, making it possible to share code between both platforms.

Take the "free" in OSXLib like the "free" in iOSLib too: You are free to use them, but you are free to send me a keep-it-up-contribution via PayPal as well. And if you use SpriteKit or SceneKit to publish a game, a free license would be nice. In every case a reference to OSXLib or this repository would be kind.  
  
OSXLib is 64 bit-savvy, uses CGFloat and external Objective C declares and as such demands Xojo 2015r4 or later. There is, however, one big difference at the moment: OSXLib is easier to separate into its frameworks – which means besides its Core Folder you can add and remove most framework folders independently.  

And please: OSX is huge. If you created an addition for OSXLib, please issue a pull request and share it with other users here. Thank you!  
  
## OSXLib Use
Just copy the project folder (OSXLib) into your Xojo Desktop or Command line project.  **Do not drag it over! This may lead to renaming problems. Copy it into your clipboard and paste it into your app, that’s safe.**  
That's all you need to get started. You do not have to care about OS X classes and objects. For many frequently used features, you can use the Class Extension Modules together with Xojo objects and data types. There is of course some conversion involved in this. So whenever you like, you can also address the OS X Classes directly. You will find many hints on the demo views that are inluded.  
It will take a lot of time to build this Wiki. Many classes are already explained for iOSLib. If in doubt, check out the [Wiki](https://github.com/UBogun/Xojo-iosLib/wiki) and of course Apple’s developer documentation.
   

OSXLib currently features:

## Frameworks
* **EssentialCore** _is a folder containing items that are (almost or fully) identical in iOS and Mac OS X and that is necessary for basic functionality in all OSXLib projects. It currently contains:_  
 * [Foundation](https://github.com/UBogun/OSXLib/wiki/Foundation): A framework module containing Foundation and Core Foundation constants, methods and structures for API calls.    
 
  
## Disclaimer
This software is delivered AS IS. You are free to use it in your project, modify it according to your needs and you are very welcome to share your contributions too.
I can not guarantee for data loss, computer problems and all that stuff that may arise from using the classes and methods, but I do guarantee that I use them myself
in my projects and have not experienced such. Therefore the usual legal warning: Use at your own risk!


## Copyright & License
Written 2016 by Ulrich Bogun, xojoblog.me. This is a private project not connected to my job as german Xojo evangelist.
This all is only possible because of the tremendous help of some extraordinary gurus sharing their wisdom on forum.xojo.com and, of course, the guys behind MacOSLib.
Therefore a copyright would be very stange and wrong. Again: OSXLib is free to use.

However, you surely can imagine this took me (and will probably take) a lot of time, and I want to continue refining the classes and adding more to them.
If you use the classes and find them useful, feel absolutely free to send me a "keep it up"-contribution via PayPal to bogun (insert at sign) satzservice.de.
The amount is completely up to you and every sum will be appreciated regardless of its height.
If you cannot afford a few bucks or don't want to: Hey, that's still ok!
Maybe you like to send me a line abot their use or add a "Uses OSXLib …" line to your splashscreen.
And if not you’re still not a bad guy. Enjoy, share, contribute.