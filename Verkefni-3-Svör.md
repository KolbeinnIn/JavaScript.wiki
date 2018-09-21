1. Prototype kerfið er leið fyrir objecta til að erfa aðferðir og properties án þess að copy-a kóðan frá þeim aðferðum.
Þegar þú skilgreinir klasa í JavaScript þá verður til object um leið með þeim klasa, það verður til physically á meðan í t.d. python þegar þú skilgreinir klasa þá þarftu að búa til instance með því að skrifa: breyta = dæmiKlasi(parameter), einungis þá verður hann til.

2. fallið Book inniheldur breytuna isbn og fallið getIsbn sem tilheyrir Book er skilgreint fyrir utan upprunalega fallið til þess að aðskilja methods og data.
Vegna þess að skrifað er: Book.getIsbn en ekki Book.prototype.getIsbn, þá erfir afkomandi ekki fallið getIsbn().<br>
Eða bókstaflega bara Book.getIsbn er að segja að Book á getIsbn functionið.

3.
```javascript
//Prototype útfærsla
function Geimflaug(speed, life, name){
	this.speed = speed;
	this.life = life;
	this.name = name;
};

Geimflaug.prototype.flaug = function () {
	return `${this.name}, speed: ${this.speed}, life: ${this.life}`
};

geimflaug1 = new Geimflaug(10,10,"Galactica")
geimflaug2 = new Geimflaug(5,15,"Midway")
geimflaug3 = new Geimflaug(15,10,"Oberyn")
 
Geimflaug.prototype.fly = function() {
	this.speed++;
};
function GeimflaugP(speed, life, name, shoot){
	this.speed = speed;
	this.life = life;
	this.name = name;
};

GeimflaugP.prototype.setLife = function () {
	this.life++;
};

geimflaug4 = new GeimflaugP(15,15,"flottnafn")
geimflaug5 = new GeimflaugP(5,20,"Tank")

GeimflaugP.prototype.__proto__ = Geimflaug.prototype;
GeimflaugP.prototype.constructor = GeimflaugP;
```
4.
```javascript
//Class útfærsla

class GeimflaugC { //C í GeimflaugC er bara til að hafa annað nafn en í prototype útfærslunni.
	constructor(speed,life,name){
		this.speed = speed;
		this.life = life;
		this.name = name;
	}	
	flaug(){
    	return `${this.name}, speed: ${this.speed}, life: ${this.life}`
	}
	fly(){
		this.speed++;
	}
}

gf1 = new GeimflaugC(10,10,"GalacticaC");
gf2 = new GeimflaugC(5,15,"MidwayC");
gf3 = new GeimflaugC(15,10,"OberynC");

class GFChild extends GeimflaugC{
	setLife(){
		this.life++;
	}
}
gf4 = new GFChild(15,15,"flottnafnC");
gf5 = new GFChild(5,20,"TankC");
```
