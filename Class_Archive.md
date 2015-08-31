Class Archive is used as managed bean of archive.xhtml page.

Properties (with setters and getters):
* ArrayList<Champion> championList - array containing data of all champions.

Methods:
* @PostConstruct public void init() - creates championList object, filling it with champions objects. Data used is pulled from database.