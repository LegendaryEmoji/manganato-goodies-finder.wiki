### Introduction

Configurations are used for getting only the specific data that you want. For example, using the configurations, you can get the data that has specific rating or views. There is also an option for removing the one from the list that you already know about.

Configurations file location, configurations file is located at the root of the folder or in other words, its in the main folder that you downloaded.

Below, you will get the properties information that you will find in configurations file.

#### genre

String type value - Genre number, you can find this in the main page [MANGA BY GENRES], click on your genre and you will get redirected to the genre page. There in the URL or the link, you will find `genre-?` it will be a number like `6` or something else like `all` depending on your genre. You have to put this number in string like this "number" replace `number` with your genre number ("6", "19", "all", etc)  

__Example__ = "genre": "6", "genre": "all"

#### genreQuery

String type or null type value - Another part of `genre`, In special cases, you will get `?bla=bla` after your genre number. This part is basically used for sorting, for example, If you go to the [HOT MANGA](https://manganato.com/genre-all?type=topview) from the main page, you get manga(s) in the highest to lowest order based on their popularity. So manganato do this because of that `?bla=bla` query property. To use this configuration property correctly, copy the part after your genre number, for example, it can be `?type=topview` so just copy and paste this in a string "?type=topview". Set this to `null` if there is nothing after your genre number.  

__Example__ = "genreQuery": "?type=topview", "genreQuery": null

#### limit

String type or number type value - Pages limit that you want to scrape. You can find the actual limit of the genre by going to that genre page, for example, [Comedy](https://manganato.com/genre-6) genre, scroll down until you find the menu to switch to the other pages, other than that, you will see `LAST` button which has the last page number and that is the actual limit of that genre or in other words, the total pages count. If you are not sure or lazy to check the limit, just set this to "auto".  

__Example__ = "limit": "auto", "limit": 10

#### minimumRating

Float type value - Only get manga(s) that has at least specific amount of rating. For example, get manga(s) that has the rating of 4.8, that would be "minimumRating": 4.8.  

__Example__ = "minimumRating": 4.7, "minimumRating": 4.3

#### minimumViews

Number type value - Similar to minimumRating but with views, get manga(s) that has at least specific amount of views. This does not includes commas `4,842,448`, instead use `4842448`  

__Example__ = "minimumViews": 1000, "minimumViews": 4842448

#### alreadyKnow

Array/List type value - Add manga(s) IDs that you have already read or know about. To get the ID of a manga, go to that manga page, for example [Mercenary Enrollment](https://readmanganato.com/manga-jz987182), at the end of the URL or the link, you will see `manga-?`, very similar to the `genre`. Copy the text after `manga-` and add it to the array. If you still don't know, [Mercenary Enrollment](https://readmanganato.com/manga-jz987182) ID is `jz987182`. So, `alreadyKnow`: ["jz987182"], to add more than 1, use comma. `alreadyKnow`: ["jz987182", "gr983826"], it goes on, just keep adding commas.                    

__Example__ = "alreadyKnow": [], "alreadyKnow": ["gr983826"], "alreadyKnow": ["gr983826", "jz987182"]

#### printingColors

Array/List type value - Different colors for printing the data, using [Colorama Fore](https://pypi.org/project/colorama/). It already has the all colors available in the `Fore` except black, since its the most default terminals color. Feel free to remove any color from it, if you don't like it. For more than 1 color, use commas, check `alreadyKnow` for examples.

__Example__ = "printingColors": ["CYAN"], "printingColors": ["CYAN", "BLUE", "WHITE", "YELLOW"]

~ Thanks