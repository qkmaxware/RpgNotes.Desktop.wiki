RpgNotes.Desktop is designed to be visually similar to many other code/markdown editors available on the market in order to be as easy as possible for new users to start with. The image below shows a small screenshot of what the app looks like. This will also be the screen that you see immediately after creating, or loading worlds on the welcome screen. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/App.Main.PNG?raw=true">
</p>

# <img width=32 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/folder.svg"> Explorer
The explorer tab is used for browsing all the content that exists in your world; articles, images, pdfs, etc. Your project directory is shown at the top of the explorer and can be clicked to be expanded, showing all the files and folders within. Likewise, each sub-folder can also be expanded. 

## Opening Files
Double clicking any file will attempt to open the file in the appropriate editor. Markdown documents are called articles, and these are any files with extensions like *.md, *.markdown, *.mkdown. When opened, they will bring up a rendered preview of the article; see [Viewing Articles](https://github.com/qkmaxware/RpgNotes.Desktop/wiki/Articles#viewing-articles). JSON files, which are often used for configuration files, will be opened into a text editor. Image files will open an image preview.

## Creating New Files
If you right-click on any file folder in the explorer, you will bring up a context menu. On this context menu there will be the option to create new markdown articles. A name can be chosen for the article (do not include the file extension in the name). For many cases, it may be desirable to randomly generate a name such as when designing an NPC for a game. To facilitate this, there is a button that looks like a dice just below the filename input field. This button, when clicked, will bring up different random name generators. Additionally, you can select an article template to use which will automatically insert content into the new file. Some templates may even provide additional options that can change how the content is generated. For instance, in the example below we are using the **Player Character** template which allows us to select an RPG system. Choosing one will result in changes to character statistics. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Explorer.Create.PNG?raw=true">
</p>

# <img width=32 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/graph.svg"> Connection Graph
The connection graph allows for visualizing how articles are interconnected. Clicking this option will open a graph editor window in the editor area. In it, each article is represented as a circle, and each connection as an arrow between the articles. For more information on the Connection Graph, see [here](https://github.com/qkmaxware/RpgNotes.Desktop/wiki/Connection-Graph). 

# <img width=32 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/map.svg"> Maps
The maps tab is used to show all maps that you have created for your world. A map is an image that is marked up with location, and region indicators. When this tab is the active tab, a list of all map files within the world are shown. Double clicking any map will bring up the [Map Editor](https://github.com/qkmaxware/RpgNotes.Desktop/wiki/Map-Editor).

## Creating a New Map
To create a new map, simply click the + button along the top of the map tab. This will bring up a new window to assist in the creation of map JSON assets. A name is required for the map as well as a base layer image. All maps are saved to `.data/.maps/` as JSON assets that can be manually edited if you know the data structure. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Map.Create.PNG?raw=true"
</p>

# <img width=32 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/calendar.svg"> Calendars
The calendar tab is used to show all the schedules created for your world. A calendar is a system of counting days, a schedule is a collection of events that occur at specific days and times. You can use this feature to create schedules of in-world events, or real world events like keeping track of session notes. For more information, see the [Schedule Viewer](https://github.com/qkmaxware/RpgNotes.Desktop/wiki/Schedule-Viewer).

## Creating Calendars
A calendar is a system of counting days. To create a new calendar simply hover your mouse above the + button on this tab and select **+ Calendar** from the resulting dropdown menu. This will bring up a popup window that will allow you to create your custom calendar. Calendars are broken down into Months and Days. You define the number and names of each month, and for each month you define the number and names of each day in the month. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Schedule.CreateCalendar.PNG?raw=true"
</p>

## Creating Schedules
A schedule is a collection of events that occur at specific days and times. To create a new schedule simply hover your mouse above the + button on this tab and select **+ Schedule** from the resulting dropdown menu. This will bring up a popup window that will allow you to create your custom schedule. A schedule's events will be automatically populated by scanning all articles within your world and selecting those that have the correct metadata. Schedules can be created using the standard Gregorian calendar system, or any custom calendar system that you create. In order for the app to correctly identify which articles should be included in a schedule, you need to provide a **FrontMatter Field Name** related to the article's metadata field in which the date of the event can be found, as well as tag filters to only include articles with specific tags. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Schedule.CreateSchedule.PNG?raw=true"
</p>

# <img width=32 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/collections.svg"> Collections
Collections are automatically generated lists of articles that match certain conditions. When the collections tab is selected, all the collections within the world are show and can be expanded to list all the articles that belong to that collection.

## Creating a Collection
To create a new collection, simply press the + button at the top of the collection tab. This will bring up a popup menu allowing you to create a name for the collection as well as providing a list of tags that are used to filter the articles that should be included in the collection. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Creation.Create.PNG?raw=true"
</p>

