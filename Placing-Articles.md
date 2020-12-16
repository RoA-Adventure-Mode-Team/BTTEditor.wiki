In the BTT version of the Adventure Mode editor, there are only 3 types of articles available:
* Terrain
* Targets
* Zones

This page will describe the usage of each article type.

# General Usage
You can create a new article from the Edit menu by selecting "Create New Article". From here, you can choose the type of article to create. 
![A highlighted target](https://i.imgur.com/ehZtcqT.png)

Once you've selected an article, you can move it using the arrow handles, and hold down the Shift key to make its movement snap to the grid. You can also modify the properties of that article on the "Properties" panel, which is on the right side by default.

All articles have a Depth property which determines their draw order.

# Terrain
Terrain refers to basic solid or platform articles. The collision of terrain is determined by their sprite, which can be set in the Properties panel. You can also create decorative terrain by switching their collision type to "None".
![Sprites](https://i.imgur.com/yg94c3u.png)

The Sprite menu shows all sprites in your character's sprites folder. You can also change the Animation Speed for animated terrain.
The "Static" property makes an article's position static relative to the camera's motion, which is useful for creating background elements.

There is currently no way to create tile-based terrain, but this is a planned feature in a future update.

# Target
Like Terrain, you can set a custom sprite for Targets through the Sprite property, but they have a default sprite if left alone. Additionally, targets can be set to have a custom destroy sprite.

The only other feature of Targets is the ability to add a path for them to move on. You can add a new point to the path through the Edit menu, or by pressing the "P" key. While a target is selected, you can preview its path, and select existing path points to move them around. As with normal articles, you can hold Shift to enabled grid snapping.
![](https://i.imgur.com/3r68lTQ.png)

Once you've added a path to a Target, the Properties panel will show a list of "Target Speeds" which determines how fast the target moves between each point on the path. When you select one of the speeds in the Properties panel, the corresponding leg of the path will show up orange.
![](https://i.imgur.com/7ewEF8i.png)

# Zone
The only type of Zone available in the BTT editor is blastzones, which instantly kill the player on contact. In addition to the normal arrow handles, Zones come with resizing handles.
![](https://i.imgur.com/eOe67kB.png)