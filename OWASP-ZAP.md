## Scans and tools
### Spider
The basic ZAP spider passively crawls a target site and looks into links to detect possible requests and expected responses. It's quite simple in execution and cannot interact with the page's JavaScript at all, but is quite fast.

### AJAX Spider
A more advanced spider that properly works with JavaScript. It will crawl through the site and interact with components (input forms will be left blank). It's much more thorough than the basic spider, but it takes longer and is still a passive, safe scan.

### Active Scan
A thorough scan that, unlike spiders, will actively attack the site. Though highly effective at finding most vulnerabilities, it takes quite long to complete and is unsafe. Due to its length, it's not usually automated and is instead a post-deployment tool. It's recommended to run a scan on fixed intervals (eg. weekly) to check the application remains up-to-date in it's security. Due to its unsafe nature, this scan should not be run on any important branches or live services, make sure you are operating in a safe environment before running an active scan.

### Baseline Scan
The most basic scan available, frequently used in CI pipelines for it's quick execution. It's nothing more than the basic spider ran on a specific Docker image, with a strict time limit. This time limit is 1 minute by default.

### Full Scan
The most involved scan available in ZAP. It will submit the target Docker image to the full scan suite, performing a basic spider scan, AJAX spider scan, and an active scan. The same precautions as Active Scan still apply. Due to it's extreme run time, it's not recommended to be used in a CI pipeline.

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

## Related Information
* OWASP Top Ten
    * Document compiled and published by OWASP ranking the most critical security vulnerabilities.
    * [Link to OWASP Top Ten page on this wiki](https://github.com/1809-Spark-usf/Resource-Management-System/wiki/OWASP#owasp-top-ten)
* OWASP Testing Guide
    * Guide published by OWASP that offers recommendations on how to implement/integrate security testing.
    * [Link to the official OWASP Testing Guide site](https://www.owasp.org/index.php/OWASP_Testing_Project)