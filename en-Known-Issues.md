# Known Issues
This page lists known issues found in Intel version of TenFourFox.   
## Other issues
* `NSSlider` (`<input type="range" />`) in webpages needs to be manipulated via keyboard (mouse doesn't work) in TenFourFox and TenFiveFox;
  * This is solved in TenFourFox FPR9 with issue [#507](https://github.com/classilla/tenfourfox/issues/507);
* Geolocation with WiFi doesn't work;
  * This is solved in TenFourFox FPR9 with issue [#361](https://github.com/classilla/tenfourfox/issues/361);
* Cannot build for Intel in DEBUG mode;
* In 64-bit builds of TenFiveFox, you cannot type anything on Leopard (and, strangely, keyboard shortcuts works);   
  * More info: <http://tenfourfox.blogspot.com/2015/06/hello-38-beta-its-nice-to-meet-you.html>
* Some PDF<sub>s</sub> might render fonts fuzilly on Mac OS X < 10.6 (i.e. Mac OS X 10.4 Tiger and Mac OS X 10.5 Leopard) — especially those made with LaTeX or which contains mathematical expressions;
  * This also applies to Firefox 16;