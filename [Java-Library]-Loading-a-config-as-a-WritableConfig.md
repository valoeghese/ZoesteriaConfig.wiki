# Loading a config file

**This page is not complete!**

Naturally, the first thing you'd want to do is load a Zoesteria Config file.
The simplest way to do this is to use `ZoesteriaConfig.loadConfig`. It takes a file parameter specifying the location of the config file, and returns an instance of `WritableConfig` with the config data.

For example, assuming a config called `myConfigFile.cfg` is present in the run directory:

```java
WritableConfig myConfig = ZoesteriaConfig.loadConfig(new File("myConfigFile.cfg"));
```

You can then access the config data with the methods on myConfig. For example, suppose the config has an integer field called "someNumber".

```java
int someNumber = myConfig.getIntegerValue("someNumber");
```

Now, say this number "someNumber" is nested in a container called "someContainer". i.e, the config is something like:

```
someContainer = {
  someNumber = 69;
}
```

There are a few ways you could access that number. One way is to use the `.` separator when calling `getIntegerValue`:

```java
int someNumber = myConfig.getIntegerValue("someContainer.someNumber");
```

The `.` separates different subfields and can be used with containers and lists to get subvalues (with lists you can use the integer indices as the "key" to get a value within it).

Another way to do this, which will be more useful if you have multiple values within that container, is to retrieve the container first as an object, then get the value from the container.

```java
Container someContainer = myConfig.getContainer("someContainer");
int someNumber = someContainer.getIntegerValue("someNumber");
```
