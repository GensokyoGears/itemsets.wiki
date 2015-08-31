Block.java      

This class describes our Block object.   
The object consists of following parameters:     
String type;    
Boolean recMath;    
Integer minSummonerLevel;    
Integer maxSummonerLevel;   
String showIfSummonerSpell;    
String hideIfSummonerSpell;   
List items;    

The class also contains basic constructor:    
public Block(String type, Boolean recMath, Integer minSummonerLevel, Integer maxSummonerLevel, String    showIfSummonerSpell, String hideIfSummonerSpell, List items)    
{ super();    
this.type = type;    
this.recMath = recMath;     
this.minSummonerLevel = minSummonerLevel;     
this.maxSummonerLevel = maxSummonerLevel;     
this.showIfSummonerSpell = showIfSummonerSpell;     
this.hideIfSummonerSpell = hideIfSummonerSpell;     
this.items = items; }     
and of course getters and setters.    