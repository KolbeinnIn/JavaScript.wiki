1. Prototype kerfið er leið fyrir objecta til að erfa aðferðir og properties án þess að copy-a kóðan frá þeim aðferðum.

2.fallið Book inniheldur breytuna isbn og fallið getIsbn sem tilheyrir Book er skilgreint fyrir utan upprunalega fallið til þess að aðskilja methods og data.
Vegna þess að skrifað er: Book.getIsbn en ekki Book.prototype.getIsbn, þá erfir afkomandi ekki fallið getIsbn().

3. 
function Geimflaug(speed, life, name){
	this.speed = speed;
	this.life = life;
	this.name = name;
};

Geimflaug.prototype.flaug = function () {
	return `${this.name}, speed: ${this.speed}, life: ${this.life}`
};
ƒ () {
	return `${this.name}, speed: ${this.speed}, life: ${this.life}`
}
geimflaug1 = Geimflaug(10,10,"Galactica")
geimflaug2 = Geimflaug(5,15,"Midway")
geimflaug3 = Geimflaug(15,10,"Oberyn")
Geimflaug.prototype.fly = function() {
	this.speed +=1;
};
function GeimflaugP(speed, life, name, shoot){
	this.speed = speed;
	this.life = life;
	this.name = name;
	this.shoot = shoot
};

GeimflaugP.prototype.setLife = function () {
	this.life += 1;
};