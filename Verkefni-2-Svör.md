1.
```javascript
let kolli = ["Kolbeinn", 1234567, 7654321];
console.log(kolli[2]);
```
2.
```javascript
console.log(family["parents"]["fathers"][1]["name"])
//bæði virkar
console.log(family.parents.fathers[1].name)
```
3. 
```javascript
let breakfast = {
    name:"The Lumberjack",
    ingredients: ["eggs","sausage","toast","hashbrowns","pancakes"],
    price:9.95
 };
```
4. 
```javascript
printAccountSummary: function(){
        return "Welcome!\nYour balance is currently $"+this.balance+" and your interest rate is "+this.interestRatePercent+"%."
    }
```
5.
```javascript
donuts.forEach(function nuts(donuts1){
    console.log(donuts1.type + " donuts cost $"+donuts1.cost+" each");
});
```
6.
```javascript
function Pizza(alegg,staerd,verd){
	this.alegg = alegg;
    this.staerd = staerd;
	this.verd = verd;
	
    this.strengur = function (){
        let s = "";
        for (let i=0; i < this.alegg.length;i++){
            s = s + this.alegg[i] + ",";
        };
		return s;
    }
	this.uppl = function (){
		return this.staerd + "("+this.strengur()+") verð: " + String(this.verd);
	}
}
pizza1 = new Pizza(["skinka","ananas"],"Stór",2395);
pizza2 = new Pizza(["skinka","pepperoni","ostur"],"Mið",2295);
pizza1.uppl();
pizza2.uppl();
```