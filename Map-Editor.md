The map editor is used for viewing, and editing the features present on a given map file. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Map.Marker.PNG?raw=true">
</p>

# Creating Maps
See [Using The App](https://github.com/qkmaxware/RpgNotes.Desktop/wiki/Using-The-App#creating-a-new-map) For details on how to create new map assets. 

# Viewer Navigation
<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Map.Options.PNG?raw=true">
</p>

| Navigation Tool | Control |
|-----------------|---------|
| Pan | Click and drag on the screen |
| Zoom In | Click on the + button in the toolbar |
| Zoom Out | Click on the - button in the toolbar |
| Reset View | Click on the ↻ button in the toolbar |

# Features
Feature are markers that can exist on a map to indicate locations, borders, regions and more. Each feature is linked to a single other article.

## Feature Description
Since features are linked to articles, clicking any feature will bring up a pop out sidebar that will show you the rendered contents of the article's markdown. This allows you to read the article about a given feature on the map.

## Feature Editing
### Adding Features
| Navigation Tool | Control |
|-----------------|---------|
| <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/newPoint.svg"> | Create a new point indicating to a specific part of the map |
| <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/newLine.svg"> | Create a new line to separate parts of the map |
| <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/newPolygon.svg"> | Create a new polygon to indicate a region of the map |

#### Adding Points
Steps:
1. Click the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/newPoint.svg"> to begin to add a new point feature to the map. 
2. Clicking anywhere after will place the point on that location. 
3. The article link input dialog will then appear along the bottom of the page and allow you to enter the name of an article which is to be linked to the given location. 

#### Adding Lines
Steps:
1. Click the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/newLine.svg"> to begin to add a new line feature to the map. 
2. Clicking anywhere after will place the first point of the line. 
3. Click again to place the second point. 
4. The article link input dialog will then appear along the bottom of the page and allow you to enter the name of an article which is to be linked to the given location. 

#### Adding Polygons
Steps:
1. Click the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/newPolygon.svg"> to begin to add a new polygon feature to the map. 
2. Clicking anywhere after will place the first point of the polygon. 
3. Continue clicking until you have at least 3 points. 
4. Press the &check; button along the top of the viewer to confirm you are done placing points. 
5. The article link input dialog will then appear along the bottom of the page and allow you to enter the name of an article which is to be linked to the given location. 

### Symbology
Features are shown symbolically on the map as markers, coloured lines, or filled polygons. You may choose to change the symbiology for a given feature to better suit its nature. 

Clicking on any feature will open the feature's article in a sidebar. However, in a second tab of this sidebar you can change the feature's symbology. For points this could mean changing the icon used to represent the point, for lines it would be the line colour, and for polygons it would be the fill colour and the amount of transparency of the polygon. 

### Saving Features
After features have been added, or edited it is a good idea to save the map file by using the **save** button located in the toolbar across the top of the page. 