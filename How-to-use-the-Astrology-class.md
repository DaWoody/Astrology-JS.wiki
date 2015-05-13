## How to use the [Astrology](Home) class
***
[Go back](Home)

Within the web-pages/applications you would like to use the class, you should include the script, within the ```<head>..</head>``` section or preferably within the last section
of the ```<body>..</body>``` section, such as for instance

```html
...
<script src="../js/astrology.js"></script>
</body>
</html>
```

Then within an actual javascript file, (could be within a jquery statement aswell), the class should be instantiated
with an optional ```connectionObject``` parameter being passed to the constructor like:

```javascript

var astrology = new Astrology();
```

or..


```javascript

var connectionObject = {
     dateDataUrl: url_to_where_to_fetch_the_date_data,
     descriptionDataUrl: url_to_where_to_fetch_the_description_data
 }

var astrology = new Astrology(connectionObject);
```

When interacting with the class there are two methods that saves the date ```addDay(dayNumber)``` that takes in a number between 1-31
and ```addMonth(monthNameOrMonthNumber)``` which takes in a string with a valid month-name such as for example *january*,
*february* etc... **or** a valid month-number string ranging from 1-12, such as *1*, *12* or *01*, *07* for instance.

```javascript

astrology.addDay(dayNumber);

astrology.addMonth(monthNameOrMonthNumber);

```

To actually get the zodiac sign  or the zodiac sign description from an astrology object,
the methods ```fetchZodiacSign``` and ```fetchZodiacSignDescription``` both fetches different strings that could be used
within the DOM-structure or as the user see fit. The ```fetchZodiacSignDescription``` method returns a description and
the ```fetchZodiacSign``` returns the zodiac name, both in the format of a string. They are called upon such as:

```
astrology.fetchZodiacSign();
astrology.fetchZodiacSignDescription();
```

To get a more hands on example on how to implement the class and use it within an actual web-application check out the [Html implementation code example](https://github.com/DaWoody/Astrology-JS/wiki/Html-implementation-code-example)

