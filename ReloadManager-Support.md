# NOTICE

This page is currently outdated as of update 1.4.0. It will be updated once I have some time to do so.

# Step 1: Adding the Maven/Gradle Dependency

### Using Maven

Inside of your Maven repositories add the following:

```xml
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
```

Then, inside of your Maven dependencies add the following:

```xml
	<dependency>
	    <groupId>com.github.amnoah</groupId>
	    <artifactId>betterreload</artifactId>
	    <version>Plugin-v1.4.0</version>
	    <scope>provided</scope>
	</dependency>
```

### Using Gradle

Inside of your Gradle repositories add the following:

```gradle
	maven { url 'https://jitpack.io' }
```

Then, inside of your Gradle dependencies add the following:

```gradle
	implementation 'com.github.amnoah:betterreload:Plugin-v1.4.0'
```

# Step 2: Add to Plugin.yml

### Dependency

If your plugin relies on BetterReload being present, you should add `BetterReload` to your depend node.

Example:
```yml
depend:
  - BetterReload
```

### Soft-Dependency

If you are only relying on BetterReload if it is present, you should add `BetterReload` to your softdepend note.

Example:
```yml
softdepend:
  - BetterReload
```

# Step 3: Use the ReloadManager

Now you can use the ReloadManager! To learn more about its methods and its return values, please check out the source code [here](https://github.com/amnoah/BetterReload/blob/main/plugin/src/main/java/better/reload/plugin/ReloadManager.java).