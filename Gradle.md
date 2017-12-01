### Gradle downloading slow
build.gradle(project)
```
buildscript { 
	repositories { 
		maven{ 
			url 'http://maven.aliyun.com/nexus/content/groups/public/'
		} 
	} 
} 
allprojects { 
	repositories { 
		maven{ 
			url 'http://maven.aliyun.com/nexus/content/groups/public/'
		} 
	} 
} 
```
