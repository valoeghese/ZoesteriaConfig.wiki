# Loading and Reading a config file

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

## Handling Containers and Lists

### Containers

Now, say this number "someNumber" is nested in a container called "someContainer". i.e, the config is something like:

```
someContainer = {
  someNumber = 69;
}
```

There are a few ways you could access that value.

**Method 1: the `.` separator**

One way is to use the `.` separator when calling `getIntegerValue`:

```java
int someNumber = myConfig.getIntegerValue("someContainer.someNumber");
```

The `.` separates different subfields and can be used with containers and lists to get subvalues.

**Method 2: getting the Container first**

Another way to do this, which will be more useful if you have multiple values within that container, is to retrieve the container first as an object, then get the value from the container.

```java
Container someContainer = myConfig.getContainer("someContainer");
int someNumber = someContainer.getIntegerValue("someNumber");
```

### Lists

If you instead have a list of values, as per the example below you can use both the methods described above, but slightly differently.

Example Config:
```
myList = [
  21;
  69;
  420;
]
```

**Method 1: the `.` separator**

This is less useful with lists, but can be useful to know the API supports this. With lists you use the integer indices as the "key" to retrieve a value from the list. For example, to retrieve the number "69" from the above config (note lists are 0-indexed, as is standard in java):

```java
int importantNumber = myConfig.getIntegerValue("myList.1");
```

**Method 2: getting the List first**

This is probably more useful with lists. Lists are stored as a `List<Object>`. Nested containers will by of the type `Map<String, Object>` and nested values will be of the type `String`.

To get the number "69" from the above config this way, you can do:

```java
List<Object> myList = myConfig.getList("myList");
int importantNumber = Integer.parseInt((String) myList.get(1));
```

If I wanted to retrieve the whole list and turn it into an int array, I could do something like this:

```java
List<Object> myList = myConfig.getList("myList");
int[] importantNumbers = new int[myList.size()];

for (int i = 0; i < importantNumbers.length; ++i) {
    importantNumbers[i] = Integer.parseInt((String) myList.get(i));
}
```

or, using streams:
```java
int[] importantNumbers = myConfig.getList("myList").stream()
    .mapToInt(obj -> Integer.parseInt((String) obj))
    .toArray();
```

