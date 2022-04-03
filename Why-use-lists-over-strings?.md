**From a List to a Dictionary in Python**

In this article I will discuss my method for getting the relevant information from the web element in a Google Flights webpage. This is part of a project for creating a webscraper in Python with the Selenium module. 

***

In this example, I have created a list containing information that has been scraped from Google Flights.
Initially, the information was in the format of a string where each piece of information was on a new line. 

![image](https://user-images.githubusercontent.com/82122466/161448125-0696838f-8395-4a44-8f58-cacb710296ab.png)

Not only is this not human readable, the number of things we are able to do with it in Python are very limited. If we wanted to know how much the flight to a city costs, how would we even begin to tell the computer where to look for it? This is where lists come in handy.

After formatting the text on the webpage, I have been able to create a list of the most important items in the webpage,
such as the city, dates, total number of stops, total flight time, and the price of the flight.

**Webpage Data List**

![image](https://user-images.githubusercontent.com/82122466/161448240-cb62e4e4-cec3-4515-828f-025c520447f6.png)

It may not look like it when the entire list is printed, but this information is actually in a much better format than if it were a string. If it were a string and we wanted the information on a specific city, we would have to know exactly how many characters were contained in the city, dates, total number of stops, total flight time, and the price of the flight. 

In a very long string, it would be easier just to read through the whole thing rather than finding that information programmatically!  

However in a list, if we want to specific information on a particular city, you may have noticed that every data type repeats on the 5th line in the list. This allows us to categorize every item as its own variable by using the slice method.

**List Slice**

![image](https://user-images.githubusercontent.com/82122466/161447136-652ee435-2e5d-405f-83d4-318221d2b0f8.png)

This could easily be sent to a variable called 'Cities' as its own list. One other way we can work with this list is to get all the information 
on a specific city. This could be achieved with the index() method. When combined with the slice method we can find information on a city without even knowing where in the list the item is.

**Index Method**

![image](https://user-images.githubusercontent.com/82122466/161447904-34ffd3bd-4d38-4bd1-bfe7-9503c82287fa.png)

Now we know where in the list that the city 'London' is, we can easily find the rest of the information about it. 

![image](https://user-images.githubusercontent.com/82122466/161447934-57b26311-63a2-4acb-aac5-7b10f765915d.png)

Because we used a list, we can add any number of cities that we want to the list and still be able to find information on them very easily. We can also store the information without manually finding the number of characters in the string we're looking for. The possibilities for what we are able to do increase dramatically. 