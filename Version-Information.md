## Version Information
***
[Go back](Home)

* v0.6
* No code changes. Just updated and added ```download``` and ```version``` information images to the *README.md*

* v0.5
* No code changes. Added version information to ```package.json``` so the class is ready to be pushed to [npm](https://www.npmjs.com)

* v0.4
* Added the method addFullDateString(dateString) which takes in a date string with the format YYYY-MM-DD
to provide an alternative way of adding the date of a user to the instantiated astrology class.

* v0.3
* Refactored the addDate() method to be called addDay(). Updated the addDay() and addMonth() methods to be a bit more robust with the input provided, should now be more flexible
towards inputs. addDay() should be able to take any number string and convert it to a number between 1-31 or at least put the default value to 31 if
the user input was not correct. The addMonth() method similiary tries to parse the month value passed in from the user,
now it will be able to parse between the numbers 1-12 and the names of the months, january, february etc.

* v0.2
* Default json data source altered to just be one file. Implementation on how to get data for description and generally the signs
are still remaining in this version, making it easier to have different api endpoints for fetching the resources.

* v0.1
* Class loads external json data at class initiation
* some public methods are accessible, for instance by saving the month and date you can get information about your zodiac sign, with a description of your traits
