The connection graph allows for visualizing how articles are related and connected. This is done by displaying every article as a dot, and every connection as a line between dots.

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Graph.PNG?raw=true">
</p>

# Viewer Navigation
| Navigation Tool | Control |
|-----------------|---------|
| Pan | Click and drag on the screen |
| Zoom In | Click on the + button in the toolbar |
| Zoom Out | Click on the - button in the toolbar |
| Reset View | Click on the ↻ button in the toolbar |

# Visualizing Articles
Each article is shown as a circular dot with a thin outline. The size of the dot is proportional to the number of connections it has to other articles. Larger dots have more connections. Underneath each article's dot is the name of the article. 

Clicking any article's dot will cause a sidebar to pop out from the right side of the screen and it will display the rendered contents of the article's markdown.

# Visualizing Connections
Connections between articles are shown as lines connecting one article to another. An arrow is used at the end of the line to indicate the directionality of the connection. Some connections may even have labels that run along the length of the line and describe the exact nature of the relationship between the articles. 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Graph.Groups.PNG?raw=true">
</p>

# Visualizing Groups
By expanding the groups window at the top left of the viewer, you can create and manage groups. Groups allow you to create conditions that if an article matches, it will be coloured differently from the other articles. This feature allows you to more easily see how articles of a certain kind are interacting with other articles. For instance, seeing which enemies are frequently used in player combat. 

## Creating Groups
To create a group, simply click the **Add +** button at the bottom of the group window when it is expanded. Give the group a name, select a colour for the group, and customize the filter it used for selecting articles that belong to the group.

## Group Filters
Group filters provide a way to create conditions that an article must meet in order to be considered a member of a group, Clicking on the **Filter** button under any group will bring up the Filter Editor allowing you to define these filters. Filters can either be compound, or simple. 

| Simple Filter | Compound Filter |
|---------------|-----------------|
| <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Graph.Groups.FilterWizard.PNG?raw=true"> | <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Graph.Groups.FilterWizard-2.PNG?raw=true"> |


### Simple Filters
Simple filters select a single condition to evaluate. A simple filter exists when a filter's mode is set to **Check**. Simple filters can check to see if an article's tags, content, or title matches the given condition.

### Compound Filters
Compound filters are filters that are composed from the results of more than one filter. The individual filters are evaluated for every article and then the results combined according to the mode of the compound filter. 

| Mode | Description |
|------|-------------|
| And | All the sub-filters must evaluate to true |
| Or | At least one of the sub-filters must evaluate to true |
| Xor | Only one of the sub-filters must evacuate to true |

