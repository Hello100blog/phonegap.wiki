## Current State of Debugging

Debugging support for PhoneGap apps is not yet as well-developed as for native apps or for pure web apps. The big lack is that when working on your mobile device or simulator, you won't have breakpoints or stack traces. Nonetheless, there's still a lot you can do.
 
## Techniques

### Desktop

Debug first on your desktop. Since you're working with javascript/html/css - you can debug most of your app on your desktop with your favorite web environment (Firebug, etc.). Depending on your app, you may want to include code that mocks up (ie., provides stubs for) the PhoneGap API, so your app doesn't croak on the desktop. Here are a couple of projects to do that:
 
- http://ripple.tinyhippos.com/ -- Ripple emulator ﻿﻿﻿runs as a Chrome plugin and provides a UI to enable you to provide data to PhoneGap API calls. 
- https://github.com/jxp/phonegap-desktop -- PhoneGap desktop: A pure javascript library, it allows you to return data from a json file for each PhoneGap API call. This allows pre-saved test data to be re-used. It is also written to be easily extendable to perform the same function for plugins.
- https://gist.github.com/476358
- https://github.com/alunny/stopgap

### Web Inspector
 
Use a Remote Web Inspector. Not quite a full-fledged debugger, web inspectors give you a live view of your code while running on your mobile device and a limited ability to interact with it. No breakpoints or stack traces but you can edit css and basically see everything except the script tab in your favorite browser-based debugger. There are three ways to do this, basically equivalent results:
 
- http://phonegap.github.com/weinre/ (Weinre)
- http://www.mobilexweb.com/blog/debugging-web-safari-phonegap-iphone-ipad (WebKit private API -- a little easier to set up, but iOS only)
- http://www.spotneedle.com (cross platform/browser)

### Log Messages
 
console.log() and alerts Once deviceReady() has fired, console output becomes available. For iOS, you can see it in the Debug Area in Xcode. For Android the tool LogCat provides the console.log() printouts. LogCat is integrated to the Android Eclipse plugin so logs from device and emulator can be seen in the UI of Eclipse.