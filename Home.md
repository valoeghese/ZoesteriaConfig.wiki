### ZoesteriaConfig Wiki

**ZoesteriaConfig** is a data format and java library, created for the _Zoesteria 2_ mod. This wiki is a work-in-progress and is intended to provide exampled and documentation on how to use the various methods in the java library, as well as explain the config format.

### Get the Official Java Library

Get it on Half of 2's Maven using gradle:

Add the maven to repositories:

```gradle
repositories {
	maven {
		name = 'HalfOf2'
		url = 'https://storage.googleapis.com/devan-maven/'
	}
}
```

Then implement into workspace:
```gradle
dependencies {
	implementation "valoeghese:zoesteriaconfig:1.3.6"
}
```