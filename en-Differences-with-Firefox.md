## Differences between the different TenFourFox 45.9 Intel versions and Firefox ESR45.9
|Feature                                |Firefox|TenFourFox|TenFiveFox|TenSixFox|Remarks                                   |
|---------------------------------------|:-----:|:--------:|:--------:|:-------:|------------------------------------------|
|HiDPi                                  |  Yes  |    No    | No (Yes) |   Yes   |Must be enabled at compile-time           |
|Mac OS X 10.4 Support                  |  No   |    Yes   |   No     |   No    |Or it won't be named TenFourFox!          |
|Mac OS X 10.5 Support                  |  No   |    Yes   |   Yes    |   No    |Internally branded as 'TenFourFox'        |
|Mac OS X 10.6 Support                  |  Yes  |    Yes   |   Yes    |   Yes   |Internally branded as 'TenFourFox'        |
|WebGL Support                          |  Yes  |    No    |(Unstable)|   Yes   |Must be enabled in `about:config`         |
|WebRTC Screen Capture                  |  Yes  |    No    |   Yes    |   Yes   |Must be enabled in `about:config` with `media.getusermedia.screensharing.allow*`|
|`-moz-appearance: toolbarbutton`       |  Yes  |    No    |   Yes    |   Yes   |This keyword is ignored on TenFourFox     |
|`-moz-appearance: checkmenuitem`       |  Yes  |    No    |   Yes    |   Yes   |Displays nothing on Leopard               |
|`-moz-appearance: -moz-mac-help-button`|  Yes  |    No    |   Yes    |   Yes   |This keyword is ignored on TenFourFox     |
|`about:newtab` favorites preview       |  Yes  |    No    |   No     |   Yes   |Redirects to a blank page when unsupported|
|Hardware acceleration                  |  Yes  |    No    |   No     |   Yes   |                                          |
    
In TenFourFox and TenFiveFox, about:newtab redirects to a blank page for technical reasons.