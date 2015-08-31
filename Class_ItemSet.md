ItemSet.java    
This class describes our ItemSet object. The object consists of following elements:    
String title;    
String type;    
String map;    
String mode;    
Boolean priority;    
Integer sortrank;    
Integer download;

Constructor:    
public ItemSet(String title, String type, String map, String mode, Boolean priority, Integer sortrank, Integer download)    
{ super();    
this.title = title;  
this.type = type;    
this.map = map;    
this.mode = mode;    
this.priority = priority;    
this.sortrank = sortrank;    
this.download = download; }    

Init function:    
public void init()    
{ type = "custom";    
map = "any"; }   
  
and getters and setters