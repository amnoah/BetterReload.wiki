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
	    <artifactId>BetterReload</artifactId>
	    <version>API-v1.0.0</version>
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
	implementation 'com.github.amnoah:BetterReload:API-v1.0.0'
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

When soft-depending, I'd recommend making sure that BetterReload is present before registering any listeners. This can be done like this:
```java
        if (Bukkit.getPluginManager().getPlugin("BetterReload") != null)
            // Register listener.
        }
```

# Step 3: Use the ReloadEvent

Now you can use the ReloadEvent like you would any other Bukkit event! 

To learn how to use Bukkit events, please check the [SpigotMC Event API wiki](https://www.spigotmc.org/wiki/using-the-event-api/).