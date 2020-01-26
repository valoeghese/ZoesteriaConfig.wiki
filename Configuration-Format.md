# Configuration Format

ZoesteriaConfig has its own configuration format, designed to be simple and user-friendly.

There are three types of data in a ZoesteriaConfig file:
* Containers
* Lists
* Values

Inline comments are also part of the config format, and are specified by the hashtag: `#`

## Containers

**Containers** are ZoesteriaConfig's equivalent of java's "maps," json's "objects," and python's "dictionaries." They are data objects which contain `key = value` pairs of data entries. They are designated via *braces*: `{}`.
<p/>
The config file itself is considered a container, however this is implicit, and braces are not used to show this.

## Lists

**Lists** are a series of indexed data entires. They merely contain multiple values, and keys are ommitted. They are indexed from 0, and designated via *brackets*: `[]`.

## Data Values

**Data Values** represent a single value, be it string, integer, float, boolean, etc. They always end with a semicolon, `;`. When inside a container, they have the format `key = dataValue;` (matching the data entry structure inside a container), and when inside a list, the format `dataValue;` (matching the data entry structure inside a list).

## Example

Here is an example ZoesteriaConfig file

<p/>

`example.cfg`
<p/>

```py
# this is a container
myContainer = {
  # this is a list
  myList = [
    { # example of a container nested in a list
      someDataValue = 5;
      anotherDataValue = hello;
    }
    [ # example of a list nested in a list
      lorem ipsum;
      dolor sit amet;
    ]
    true;
    someValue;
  ]
  myDataValue = 4.5;
}

someOtherDataValue = false;