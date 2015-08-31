DNDView.java   
This is the main class used for creating the Item Sets. We are declaring the following elements:    
private List item;    
private List droppedItems;    
private List submitedItems;    
private List allItems;    
private Item selectedItem;    
private List blockList;    
public ItemSet itemSet;    
public Block block;    
ArrayList championList;    
String search;    
String username;    
public Integer selectedChampion;
    
Functions:   
   
* init() function: The first part of the function inserts default values into the variables. The second part (in the try{}), is used to fill our championList from the database.
   
* select function is used to filter items visible when creating the Item Set.
   
* submitItemSet function inserts the created Item Set into the itemsets table in our database.
   
* createJson function checks if all required fields are filled and then (if everything is ok) it creates the item set .json file form submited blocks and data. It also initializes the submitItemSet function and initiates the download of the .json file.

* onItemDrop function adds items to the blocks itemlist that are dragged and dropped into the block, when creating the Item Set.

* submitBlock function checks if all required information in current block are filled, and then it adds this new block int the submited block list.

* deleteItem function deletes the item form the current block.

* deleteBlock function deletes a block from the submited block list.

* showMessage function is a function that displays messages for the user.