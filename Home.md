# Guide
## Install PhantomJS
[PhantomJS](http://phantomjs.org/) is used as a headless browser to generate the static page.

Please [download](http://phantomjs.org/download.html) it and extract the content to the web site server.

## Add AngularSEO Filter to Project

Download AngularSEO Filter and extract it. There are 2 ways to use it:

1. Because I haven't add it to the global maven repositoy, so please import angular-seo project to your Eclipse and add angular-seo/angular-seo-filter to your project's dependencies.
![](http://angularseo.net/images/add_dependency.png)

2. Or add the libs/.jar to web-app/WEB-INF/lib. 

3. Or add the libs/angular-seo-filter-1.0.jar to web-app/WEB-INF/lib and add the following maven dependencies to your Maven project:
```
	<dependency>
		<groupId>org.seleniumhq.selenium</groupId>
		<artifactId>selenium-java</artifactId>
		<version>2.46.0</version>
	</dependency>
	<dependency>
		<groupId>com.github.detro.ghostdriver</groupId>
		<artifactId>phantomjsdriver</artifactId>
		<version>1.0.1</version>
	</dependency>
	<dependency>
		<groupId>org.slf4j</groupId>
		<artifactId>slf4j-api</artifactId>
		<version>1.7.12</version>
	</dependency>
	<dependency>
		<groupId>commons-io</groupId>
		<artifactId>commons-io</artifactId>
		<version>2.4</version>
	</dependency>
```

## Config Filter in web.xml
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

## Visit Your Site Once
The embed crawler will start to crawl the site when receiving the first request. So you need to vist the site once to trigger it. 

After generating the static pages snapshot, it won't crawl again before next schedule time. It dependents on cacheTimeout setting. 

If you want it crawling again right once, please delete the cache.properties in the cache folder and restart the web server again.

# FAQs

## Can search engine crawls the ng-click link with AngularSEO Filter?

Yes, but it should be surrounded with href link, the href link value can be '#' or just 'javascript:void(0)'. Because AngularSEO Filter will try to get the true link by clicking it. When generating the rendered static page, all links will be replaced with the true link by clicking test.

e.g.
```
<a href="javascript:void(0)"><li ng-click="topicClick()">...</a>
<a href="#" ng-click="topicClick()">...</a>
```