# **<p align=center> Welcome to the Nether Fortress, home of Withers!**
**<p align=center> Check this page regularly for news and important information about the bot.**
<br>

### **_<p align=center> What's New_**
<br>

**v2.2.3**
  - Fixed a bug that caused the bot to happily ignore you (or pull a random list from the backrooms) if you pasted the wrong PCPP link.
  - Added proper support for multiple items in the same category for Geizhals, fixing a bug that caused items to be assigned the wrong quantity.
  - Zero-quantity Geizhals items are now supported.
  <br>

**v2.2.2**
  - Fixed a menagerie of bugs with buildapc.gg links; they should now all parse correctly, even the Swedish ones!
  - Added support for Hinta.fi.
  <br>

**v2.2.0**
  - Added support for the Geizhals network, Tweakers, Buildapc.gg, and Meupc.
  - Changed webdriver settings to improve usability -- this prevents errors about an incorrect chromedriver version.
  - Webdriver user agents now update automatically when the bot is started.
  - Updated requirements.txt to include requests.
  <br>

**v2.1.0**
  - ~~Added support for PCPriceTracker.in build links.~~ Well, this didn't last long; cloudflare updated and our production instance is getting captcha'd *hard*. If you want to try this module yourself, run the bot with the command line argument ``--use-extended-modules``. We're currently looking into a workaround to make PCPT support more reliable.
  - Links to individual parts in PCPP lists now match the country of the full list.
  - The bot can now recieve DMs in a channel of your choice. *(experimental)*
  - Changed how the webdriver is structured, tailoring settings to each site for improved reliability and performance.
  <br>

  **v2.0.1**
  - Fixed a bug that caused completed builds to revert to american links while parsing.
  - Improved invalid link detection.
  - Added country flag indicator to PCPP lists.
  <br>

  **v2.0.0**
  - We recently restructured the code to be more modular and more powerful; this should improve performance as well as making it easier for us to add new features and more retailers.
  - Fixed a bug that could cause the bot to crash or hang after running for long periods of time
  - Added support for PCPartPicker completed builds and saved part lists.
  - The bot now detects invalid or empty PCPartPicker links and sends a warning if it finds them.
  <br> 
    
  **v1.1.0**
  - Purchased parts are now indicated as purchased.
  - Parametric filters are now indicated with a *.
  - Total field differentiates purchased parts.
  - Identical parts now concatenate into a single line.

<br>

### **_<p align=center> What's Next_**<br> 

  - Integrate support for additional PC building site lists (suggestions on sites to add are appreciated!)
  - Add client side latency/performance/load metrics
  - Implement sharding algorithm for better load balancing
  -  *and much, much more planned...*
