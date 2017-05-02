This page holds common troubles you might face during webdriver automation.

### Calling maximize function throws an error

Example:

```clojure
etaoin.api> (def driver (chrome))
#'etaoin.api/driver
etaoin.api> (maximize driver)
ExceptionInfo throw+: 
{:response {
:sessionId "2672b934de785aabb730fd19330cf40c", 
:status 13, 
:value {:message "unknown error: cannot get automation extension\nfrom unknown error: page could not be found: chrome-extension://aapnijgdinlhnhlmodcfapnahmbfebeb/_generated_background_page.html\n  
(Session info: chrome=57.0.2987.133)\n  (Driver info: chromedriver=2.27.440174 (e97a722caafc2d3a8b807ee115bfb307f7d2cfd9),platform=Mac OS X 10.11.6 x86_64)"}}, 
:path "session/2672b934de785aabb730fd19330cf40c/window/CDwindow-643b5b90-a874-4510-be87-34868029b5e6/maximize", 
:payload nil, 
:method :post, 
:type :etaoin/http-error, 
:port 9515, 
:host "127.0.0.1", 
:status 200, 
:driver {:type :chrome, 
         :host "127.0.0.1", 
         :port 9515, 
         :url "http://127.0.0.1:9515", 
         :locator "xpath", 
         :env {}, 
         :args ["chromedriver" "--port=9515"], 
:process #object[java.lang.UNIXProcess 0x21629e4a "java.lang.UNIXProcess@21629e4a"], 
:session "2672b934de785aabb730fd19330cf40c"}}  
slingshot.support/stack-trace (support.clj:201)
```

Solution:

Just update your `chromedriver` to the last version. Tested with 2.29, works fine. People say it woks as well since 2.28. 

Remember, `brew` package manager has the outdated version 2.27. You will probably have to download binaries from the [official site][chromedriver-dl].

See the [related issue][maximize-issue] in Selenium project.

[maximize-issue]:https://github.com/SeleniumHQ/selenium/issues/3508
[chromedriver-dl]:https://sites.google.com/a/chromium.org/chromedriver/downloads
