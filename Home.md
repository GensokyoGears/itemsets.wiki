Here is technical documentation about GG Itemsets Project.


123123123213
123123123123123
12312312312

3123123123
3123123213
12312312321

1. Java application "itemsets"
In our java application we are using two java packages: "itemset" and "local"

1.1 Java package "itemset"
This java package contains 8 java classes:

1.1.1 Item.java
This class describes our Item object. The object consists of following parameters:
String name;
String id;
String image;
String description;
String plaintext;
Integer count;

The class also contains basic constructor:
public Item(String name, String id, String image, String description, String plaintext, Integer count) {
	super();
	this.name = name;
	this.id = id;
	this.image = image;
	this.description = description;
	this.plaintext = plaintext;
	this.count = count;
}

and getters and setters for all elements.

1.1.2 Block.java
This class describes our Block object. The object consists of following parameters:
String type;
Boolean recMath;
Integer minSummonerLevel;
Integer maxSummonerLevel;
String showIfSummonerSpell;
String hideIfSummonerSpell;
List<Item> items;

The class also contains basic constructor:
public Block(String type, Boolean recMath, Integer minSummonerLevel, Integer maxSummonerLevel,
			String showIfSummonerSpell, String hideIfSummonerSpell, List<Item> items) {
		super();
		this.type = type;
		this.recMath = recMath;
		this.minSummonerLevel = minSummonerLevel;
		this.maxSummonerLevel = maxSummonerLevel;
		this.showIfSummonerSpell = showIfSummonerSpell;
		this.hideIfSummonerSpell = hideIfSummonerSpell;
		this.items = items;
	}
and of course getters and setters.

1.1.3 ItemSet.java
This class describes our ItemSet object. The object consists of following elements:
String title;
String type;
String map;
String mode;
Boolean priority;
Integer sortrank;
Integer download;

Constructor:
public ItemSet(String title, String type, String map, String mode, Boolean priority, Integer sortrank, Integer download) {
		super();
		this.title = title;  
		this.type = type;
		this.map = map;
		this.mode = mode;
		this.priority = priority;
		this.sortrank = sortrank;
		this.download = download;
	}
Init function:
public void init() {
    	type = "custom";
    	map = "any";
    }
and getters and setters

1.1.4 DNDView.java
This is the mair class used for creating the Item Sets
We are declaring the following elements:
private List<Item> item;
private List<Item> droppedItems;
private List<List> submitedItems;
private List<Item> allItems;
private Item selectedItem;
private List<Block> blockList;
public ItemSet itemSet;
public Block block;
ArrayList<Champion> championList;
String search;
String username;
public Integer selectedChampion;

next we have the init() function:
The first part of the function inserts default values into the variables.
The second part (in the try{}), is used to fill our championList from the database.

select function is used to filter items visible when creating the Item Set.

submitItemSet function inserts the created Item Set into the itemsets table in our database.

createJson function checks if all required fields are filled and then (if everything is ok) it creates the item set .json file form submited blocks and data. It also initializes the submitItemSet function and initiates the download of the .json file.

onItemDrop function adds items to the blocks itemlist that are dragged and dropped into the block, when creating the Item Set.

submitBlock function checks if all required information in current block are filled, and then it adds this new block int the submited block list.

deleteItem function deletes the item form the current block.

deleteBlock function deletes a block from the submited block list.

showMessage function is a function that displays messages for the user.
