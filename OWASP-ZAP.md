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

## Simon Bennett
Project leader of OWASP Zap and member of the Mozilla security team. Due to low degree of official documentation, Simon is a highly valued source and any response by him to questions posted on the OWASP boards or other sources are the best we can usually get. 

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

## Related Information
* OWASP Top Ten
    * Document compiled and published by OWASP ranking the most critical security vulnerabilities.
    * [Link to OWASP Top Ten page on this wiki](https://github.com/1809-Spark-usf/Resource-Management-System/wiki/OWASP#owasp-top-ten)
* OWASP Testing Guide
    * Guide published by OWASP that offers recommendations on how to implement/integrate security testing.
    * [Link to the official OWASP Testing Guide site](https://www.owasp.org/index.php/OWASP_Testing_Project)