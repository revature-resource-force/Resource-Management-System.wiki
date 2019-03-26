## ZAP
ZAP is an open-source security tool for finding security vulnerabilities through penetration testing. It's built to be accessible by beginners while also having extensive tools for the more experienced. While its passive scans are safe to run, the more thorough active scans will actively attack the application; **do not include sites you have no permission to attack in the context of your scans**. [This site](webscantest.com) is built with established security vulnerabilities and is a good sandbox to run scans in and get used to utilizing ZAP.

***

## Scans and tools
### Spider / Passive Scan
The basic ZAP spider passively crawls a target site and looks into links to detect possible requests and expected responses. It's quite simple in execution and cannot interact with the page's JavaScript at all, but is quite fast.

### AJAX Spider
A more advanced spider that properly works with JavaScript. It will crawl through the site and interact with components (input forms will be left blank). It's much more thorough than the basic spider, but it takes longer and is still a passive, safe scan.

### Active Scan
A thorough scan that, unlike spiders, will actively attack the site. Though highly effective at finding most vulnerabilities, it takes quite long to complete and is unsafe. Due to its length, it's not usually automated and is instead a post-deployment tool. It's recommended to run a scan on fixed intervals (eg. weekly) to check the application remains up-to-date in it's security. Due to its unsafe nature, this scan should not be run on any important branches or live services, make sure you are operating in a safe environment before running an active scan.

### Baseline Scan
The Baseline Scan is a scripted scan bundled within a Docker image. It is intended to be a quick and easy to integrate into CI/CD pipelines. The baseline scan will run a time limited spider scan and will record the results of the resulting passive scan. The spidering time is configurable, but defaults to 1 minute.

Note that use of Baseline Scan requires Docker as a dependency.

* https://github.com/zaproxy/zaproxy/wiki/ZAP-Baseline-Scan

### Full Scan
The Full Scan is a scripted scan bundled within a Docker image. It will submit the target Docker image to the full scan suite, performing a basic spider scan, AJAX spider scan, and an active scan. The same precautions as Active Scan still apply. Due to it's extreme run time, it's not recommended to be used in a CI pipeline.

Note that use of Full Scan requires Docker as a dependency.

* https://github.com/zaproxy/zaproxy/wiki/ZAP-Full-Scan

***

## Related Plugins
### Jenkins
OWASP ZAP provides an official plugin for integration with Jenkins CD Pipeline.
* https://plugins.jenkins.io/zap

### SonarQube
There is a third-party plugin for SonarQube that adds support for importing ZAP generated reports.
* https://github.com/Coveros/zap-sonar-plugin

**It is important to note that this plugin is not supported by SonarCloud.**

***

## Authentication
Authentication is an important and often difficult step of penetration testing; without proper authentication set up, a scan cannot access the deeper functionality of the application, nor the exchange of sensitive user data. ZAP was designed to handle the basic forms of authentication and it has extensive script compatibility to handle the more complex methods. Authentication is tied to a specific context along with some regular expression that ZAP will look for in responses to verify if it's logged in or not; the clearer this information, the better. 

There are two main ways to handle authentication. The first is to set it up through ZAP using the methods listed below. If properly configured, ZAP will be able to detect when it's logged out and rectify it immediately; it will also allow ZAP to have a wide variety of user profiles that it can use to scan, granting it a wider source to test. However, the setting up is not only poorly documented, but may be outright impossible for certain methods of authentication; third party authentication is specially problematic as it involves navigating to outside sources that we have no permission to attack. 

Another way is to authenticate outside of ZAP, then transition into using ZAP to test the application with this established user session. Though this may be the more appropriate way to handle the problematic third party authentication, it has its issues as well: ZAP's scanning will naturally explore the function to log out, which will cause it to lose its session and locking itself out of the application. Though we don't have the functionality to specify when to logout, we can exclude this function entirely from the context, which will allow ZAP to perform a thorough scan without the risk of losing the session mid-way. However, this also means that ZAP will not be able to test the logout function itself for any potential vulnerabilities. To properly and thoroughly scan this application, it may require extensive configuration or the use of other software in tandem with ZAP.

### Manual Authentication
With this rather poorly documented authentication, ZAP will authenticate itself into the application by using an established active session. Sessions can be managed through the HTTP Session Management tools built into ZAP, which is pre-programmed to recognize and store the common tokens used (such as JSessionId) as well as cookies. However, it doesn't seem to work properly and may require either further setting up, or for the request-response exchanges to be more informative about the session tokens/data. Provided you can authenticate through a proxied browser and get a working session, ZAP should be able to latch onto it and do its scanning. For automation, this may require a login script outside of ZAP.

### Form-Based Authentication
The most thoroughly documented form of authentication available in ZAP. It deals with the basic form-based authentication where a username and password combination is entered into fields and sent over to the back-end to authenticate. You can define users within a context with their own username and passwords and switch between them with ease, allowing to scan various user scopes. Refer to the video section for a plethora of live demos of this authentication in action.

### Script-Based Authentication
ZAP has extensive script integration and allows for their use in authenticating a user. It allows for multiple common scripting languages (such as JavaScript), but it prefers Zest, a scripting language created by Mozilla for the express purpose of security testing. Zest is highly UI-based, allowing users to easily generate complex scripts without necessarily knowing the language. A user can "record a Zest script", essentially having ZAP monitor their activity through a proxied browser and generate a script that follows their actions. Be mindful that most of the requests sent during a script recording are consequences of previous requests and not necessary to include in the script, one should review the generated script and trim it down to the essentials. 

ZAP scripts have proven to be quite problematic and will frequently freeze the application for extended periods of time while doing seemingly menial tasks. Great care should be taken to keep scripts as concise as possible. This may make scripting through ZAP unfeasible in the long-term. 

***

## Video Resources

* [Security Testing with OWASP ZAP in CI/CD - Simon Bennetts - Codemotion Amsterdam 2017](https://www.youtube.com/watch?v=o_JZRgQMF4Q)
    * Video of a conference given by Simon Bennett. Covers the basics of what it is, what it's capable of, and common uses. Broader view of the tool.
    * Timestamps of note:
        * [(14:40)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=14m40s) Baseline Scan using Docker.
        * [(19:00)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=19m0s) Full Scan.
        * [(23:00)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=23m0s) Useful command line options and settings.
        * [(30:00)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=30m0s) Exploring the application.
* [Automating OWASP ZAP](https://www.youtube.com/watch?v=3vVnMh6AUkk)
    * Video of a more compact presentation by Simon Bennett. Covers the same content as the other video above, but goes into further detail with code samples and demos. More precise view of the tool.
    * Timestamps of note:
        * [(11:00)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=11m0s) Baseline Scan discussion.
        * [(13:00)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=13m0s) Baseline Scan demo.
        * [(20:25)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=20m25s) Full Scan.
        * [(26:40)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=26m40s) API demo.
        * [(31:10)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=31m10s) Exploring the application.
        * [(33:00)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=33m0s) Spider API demo.
        * [(49:40)](https://www.youtube.com/watch?v=o_JZRgQMF4Q&t=49m40s) Authentication.
* [Simon Bennetts - OWASP ZAP Advanced Features](https://www.youtube.com/watch?v=SmY8D8VTWdI) (2014)
    * Video detailing some of the more advanced tools and features used by ZAP. It includes several live demos showing how to use these tools. Video is from 2014, so some variation with the current version of ZAP should be expected.
        * [(7:00)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=7m0s) Contexts overview.
        * [(9:55)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=9m55s) Basic authentication with contexts.
        * [(14:00)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=14m0s) Contexts and single-page applications.
        * [(16:40)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=16m40s) Advanced scanning.
        * [(22:16)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=22m16s) Scripting overview.
        * [(25:48)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=25m48s) Authentication scripting.
        * [(28:05)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=28m05s) Zest scripting.
        * [(37:30)](https://www.youtube.com/watch?v=SmY8D8VTWdI&t=37m30s) Plug n Hack
### Simon Bennett
Project leader of OWASP Zap and member of the Mozilla security team. Due to low degree of official documentation, Simon is a highly valued source and any response by him to questions posted on the OWASP boards or other sources are the best we can usually get. 

## Related Information
* OWASP Top Ten
    * Document compiled and published by OWASP ranking the most critical security vulnerabilities.
    * [Link to OWASP Top Ten page on this wiki](https://github.com/1809-Spark-usf/Resource-Management-System/wiki/OWASP#owasp-top-ten)
* OWASP Testing Guide
    * Guide published by OWASP that offers recommendations on how to implement/integrate security testing.
    * [Link to the official OWASP Testing Guide site](https://www.owasp.org/index.php/OWASP_Testing_Project)