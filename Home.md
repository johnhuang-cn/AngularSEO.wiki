Welcome to the AngularSEO wiki!

# Guide
## Install PhantomJS
[PhantomJS](http://phantomjs.org/) is used as a headless browser to generate the static page.

Please [download](http://phantomjs.org/download.html) it and extract the content to the web site server.

# Add AngularSEO Filter to Project

Download AngularSEO Filter and extract it. There are 2 ways to use it:

1. Because I haven't add it to the global maven repositoy, so please import angular-seo project to your Eclipse and add angular-seo/angular-seo-filter to your project's dependencies.
![](http://angularseo.net/images/add_dependency.png)

2. Or add the lib/*.jar to your web app/WEB-INF/lib. 

# Config Filter in web.xml
The following is a sample:
```
<filter>
	<filter-name>SEOFilter</filter-name>
	<display-name>SEOFilter</display-name>
	<description>AngularSEO Filter</description>
	<filter-class>net.angularseo.SEOFilter</filter-class>
	<!-- The path to the PhantomJS binary -->
	<init-param>
		<param-name>phantomjs.binary.path</param-name>
		<param-value>C:\\phantomjs2.0\\bin\\phantomjs.exe</param-value>
	</init-param>
	<!-- The time waiting the JS page to finish the dynamic loading, unit is second.-->
	<init-param>
		<param-name>waitForPageLoad</param-name>
		<param-value>3</param-value>
	</init-param>
	<!-- Filter already embed google, bing, baidu UserAgent keywords,
	     If you want to support more, add them and split with |
	 -->
	<init-param>
		<param-name>robotUserAgents</param-name>
		<param-value>YodaoBot|Zealbot</param-value>
	</init-param>
	<!-- The interval that SEOFilter update the static page snapshot -->
	<init-param>
		<param-name>cacheTimeout</param-name>
		<param-value>24</param-value>
	</init-param>	
	<!-- The path to save the static version pages -->
	<init-param>
		<param-name>cachePath</param-name>
		<param-value>c:\\cache</param-value>
	</init-param>
	<!-- crawlDepth is used to limited the crawl depth -->
	<init-param>
		<param-name>crawlDepth</param-name>
		<param-value>10</param-value>
	</init-param>
	<!-- The default page encoding of this site -->
	<init-param>
		<param-name>encoding</param-name>
		<param-value>UTF-8</param-value>
	</init-param>		
</filter>
<filter-mapping>
	<filter-name>SEOFilter</filter-name>
	<url-pattern>/*</url-pattern>
</filter-mapping>
```

# Visit Your Site Once
The embeded crawler will start to crawl the site to generate the static pages when receving the first request. So you need to vist the site once to trigger it. 

After generating the first static pages snapshot, it won't crawl again before next schedule time. It dependents on cacheTimeout setting. 

If you want it crawling again right once, please delete the cache.properties in the cache folder and restart the web server again.

# FAQ