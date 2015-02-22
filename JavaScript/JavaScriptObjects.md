JavaScript Objects
------------------

In this chapter we will start with a quick overview of the some built in JavaScript Objects such as Arrays. After covering the basics about these topics we will move on to our main subject, which is creating custom JavaScript Objects.

###Object Maps

After all our talk about if..else and **switch** statements it is worth noting
that JavaScript provides a third mechanism that is arguable a much better 
solution to this kind of problem. Consider the following example:

```
var funcBranch = function(stateAbbreviation) {

	var stateMap = {
		'AL': 4800736,
		'CA': 38053956,
		'TX': 25901361,
		'WA': 6830038
	}

	console.log('The population of ' + stateAbbreviation + ' = ' + stateMap[stateAbbreviation]);
};
```

In this code we create a small object called stateMap. We can then pull out the
value we want by simply writing the following simple expression:

	stateMap[stateAbbreviation]

If, for instance, stateAbbreviation were equal to 'WA', then this expression
would return 6830038. This code is concise, easy to read, and it performs
well. 

Note that you could perform more complex operations by setting up an object
that contains functions:

```
var stateMap = {
	'AL': function() {
		return 4800736 /100;
	},
	'CA': function() {
		return 38053956 / 100;
	},
	etc...
}
```

This makes the solution *functionally* equivalent to a switch statement, since
each option can consist of a series of statements. For instance you could write
something like this:

```
var funcBranch2 = function(stateAbbreviation) {
		var stateMap2 = {
			'AL': function() {
				return 4800736 /100;
			}(),
			'CA': function() {
				return 38053956 / 100;
			}(),
			'TX': function() {
				return 25901361 / 100;
			}(),
			
			'WA': function() {
				return 6830038 / 100;
			}()
		}
		
		console.log('The population of ' + stateAbbreviation + ' = ' + stateMap2[stateAbbreviation]);		
	};
```

If that is just too esoteric for your tastes, then you can write:

```
var funcBranch2 = function(stateAbbreviation) {
	var stateMap2 = {
		'AL': function() {
			return 4800736 /100;
		},
		'CA': function() {
			return 38053956 / 100;
		},
		'TX': function() {
			return 25901361 / 100;
		},
		
		'WA': function() {
			return 6830038 / 100;
		}
	}
	
	var bar = stateMap2[stateAbbreviation];
	console.log('The population of ' + stateAbbreviation + ' = ' + bar());
};
```

It's really just a question of when you want the function to execute. The
first case saves you a bit of code, but it is arguable going to a bit hard
for some people to read.

The example program is on GitHub, in JsObjects:

[JsObjects/JavaScript/Syntax/Branching01](https://github.com/charliecalvert/JsObjects/tree/master/JavaScript/Syntax/Branching01)

###Sorting

Here is code for sorting an array called **presidents** by first name:

	var sort = function(){
		presidents.sort(function (a, b) {
			if (a.firstName > b.firstName) {
				return 1;
			} else if (a.firstName < b.firstName) {
				return -1;
			} else { 
				return 0;
			}
		});
	};

Properties and Constants
------------------------

See this example:

- [Constants](Constants.html)

##Dictionaries {#dictionaries}


JavaScript Dictionaries are Associative Arrays. JavaScript objects are a comma separated list of key value pairs:


	var myObject = {
		a: 1,
		b: 2,
		c: 'three'
	};

The begin with an open curly brace and end with a close curly brace 
and a semicolon.

In myObject, **a**, **b** and **c** are all **keys** and **1**, **2** 
and **'three'** are **values**.

If a **value** is a function then we call it a method:

	var objectWithMethod = {
		a: 1,
		b: 2,
		getThree: function() {
			return 3;
		}
	};


Classes
-------

There is no such thing as a JavaScript class. Instead, JavaScript has
objects. You can't declare the class for a JavaScript object.

To the degree that we can talk coherently about classes in JavaScript,
we can do so by focusing on their prototype. All the members of a class
share the same prototype. If two objects have the same prototype, then
they are members of the same class.

Two constructors with quite different contents are nonetheless members
of the same class if they have the same prototype. (Example needed. Did I 
lose it, I thought I had one?)

By convention, objects and functions that need to be called with the **new** 
operator begin with a capital letter, while methods and functions begin with 
lower case letters.

Creating Objects {#createObjects}
-------

You can declare an object like this:

    var myObject = {};
    
This type of object declaration is called an **object literal**. You can compare
this to using the new operator, which produces the same result:

	var myObject = new Object();

When you declare an object as we do **myObject**, we usually don't call
**new** on it. As discussed above, the following two statements are essentially identical:

    var myObject = {};
    var myObject = new Object();

However, we prefer the first.

## Properties and Methods

The next two section briefly outline properties and methods. Once you have had a glimpse of the 
basic syntax, I will circle back around and discuss both properties and methods in more depth.

- [Properties in Depth](#properties)
- [Methods](#methods)

### Property Introduction {#propIntro}

Inside the curly braces of your object literal you can define your object. 
Objects are merely a list of name:value pairs:

```
var myObject = {
	a: 1,
	b: 2,
	c: 'three'
};
```

Each name:value pair shown in the above example is called a property. In the 
first example, **a** is the property name, and **1** is the property value. 

###Method Introduction {#methodIntroduction}

Here is how to add a method to your object:

```
var myObject = {
	a: 1,
	b: 2,
	c: 'three',
	four: function() {}
};
```

Note that this function is just another key:value, or name:value pair:

```
name | value
four | function() {}
```

Besides properties and methods, objects can also contain other objects. 
Through a feature called a **prototype**, objects can implement inheritance.

Unless you specify otherwise, JavaScript objects can be modified at any 
time. In particular, anyone who can execute code in your runtime can add or 
delete methods or properties. EcmaScript 5 provides means of making objects
immune to this kind of manipulation.

###Properties {#properties}

As stated above, properties are name value pairs, where name is a string.

    var myObject = { 'myProperty': 12 };

The above code declares a simple object with a single property called
**myProperty**. The value of **myProperty** is twelve. We talk of
properties of this type as being key:value pairs. The **key** is
**myProperty** and the **value** is **12**.

The quotes around a property name are optional if the name is a legal
Javascript identifier:

    var myObject = { myProperty: 12 };

You can access a property with either of two notations:

    myObject.myProperty;
    myObject['myProperty']; 
    
You can then treat the property as you would explect. Here I try to run
through the common permutations for accessing **myProperty**.
    
```
var myObject = {
	myProperty : 12
};

console.log(myObject.myProperty);
console.log(myObject["myProperty"])

myObject['myProperty'] = 3;
var valueA = myObject.myProperty;
console.log(valueA);

myObject.myProperty = 5;
var valueB = myObject['myProperty'];
console.log(valueB);
```

This syntax is less than ideal, however, since we are repeating the string
*myProperty* multiple times. A useful solution would look like this:

```
var myObject = {
	myProperty : 12
};

var myProperty = "myProperty";

console.log(myObject.myProperty);
console.log(myObject[myProperty]);

myObject[myProperty] = 3;
var valueA = myObject.myProperty;
console.log(valueA);

myObject.myProperty = 5;
var valueB = myObject[myProperty];
console.log(valueB);
```

I hesitated to show you this second solution as the first take because you
might get confused by the expression **myObject[myProperty]**. In this code
**myProperty** refers to the string declared near the top of the listing. 
Hungarian notation is usually not useful in JavaScript, but if we bring 
it back for a moment, our code would look like this:

```
var myObject = {
	myProperty : 12
};

var myPropertyStr = "myProperty";

console.log(myObject.myProperty);
console.log(myObject[myPropertyStr]);

myObject[myPropertyStr] = 3;
var valueA = myObject.myProperty;
console.log(valueA);

myObject.myProperty = 5;
var valueB = myObject[myPropertyStr];
console.log(valueB);
```

Notice that we now declare the string that represents the name of our property
like this:

var myPropertyStr = "myProperty";

Hopefully that makes code like the following easier to read:

```
var myPropertyStr = "myProperty";

console.log(myObject.myProperty);
console.log(myObject[myPropertyStr]);
```

In any case, regardless of which permuation of the program you use, the 
output looks like this:

    >node index.js
    12
    12
    3
    5

- [The source is in JsObjects](https://github.com/charliecalvert/JsObjects/tree/master/JavaScript/Objects/ObjectNameValue)

Though both examples are legal, the first is much more common.

[Try it.](BasicSyntax.html#sameProprties)

###Objects with Multiple Properties {#multipleProperties}

To declare an object with multiple properties, separate them with
commas:

    var myObject = {    
        myProperty01: 12,
        myProperty02: 4                   
    };

Here is a JavaScript object with three properties, one of which is a
function:

    var myObject = {    
        myProperty01: 12,
        myProperty02: 4,
        myFunction: function() {
            return this.myProperty01 + this.myProperty02; 
        }                   
    };

If you have more than one function, separate them with commas:

    var myObject = {    
        myProperty01: 12,
        myProperty02: 4,
        addProperties: function() {
            return this.myProperty01 + this.myProperty02; 
        },
        multiplyProperties: function() {
            return this.myProperty01 * this.myProperty02; 
        }                   
    };

    console.log(myObject.multiplyProperties());

Note that we call the function **multiplyProperties** by writing:

    myObject.multiplyProperties()

In this case, it yields the result **48**, as shown in the program from
JsObjects called ObjectDemo01:

    JsObjects/Syntax/ObjectDemo01

**Note** We use the keyword **var** when declaring **myObject**
but not when we declare **myProperty01** or **addProperties**. This can
be confusing to newcomers, but the rule is simple and relatively
reasonable: the properties of an object are not declared with **var**.

###Enumerating Properties

There are several ways to get a list of the properties on an object. Consider this object:

```
var myObject = {
    myProperty01 : 12,
    myProperty02 : 4,
    addProperties : function() {'use strict';
        return this.myProperty01 + this.myProperty02;
    },
    multiplyProperties : function() {'use strict';
        return this.myProperty01 * this.myProperty02;
    }
};
```

We can get the list of properties on the object:

    var keys = Object.keys(myObject);
    
The call to **Object.keys** returns a list of all the properties on **myObject**. As a result, **keys** now has the following properties:

    ["myProperty01", "myProperty02", "addProperties", "multiplyProperties"] 
    

We can also do this:

    for (property in myObject) {
        display(property);
    };
    
The for loop shown above yields the following output.

    myProperty01
    myProperty02
    addProperties
    multiplyProperties  

Because the world is a fussy place, it is usually considered best to do the following:

    for (property in myObject) {
        if (myObject.hasOwnProperty(property)) {
            display(property);
        }
    };
    
If you **use strict** then it is an error to omit the **if** clause. The **hasOwnProperty** method returns only properties declared on an object, and not those properties inherited by an object. For instance, **hasOwnProperty** returns true for **myProperty01** but false for the inherited **toString** property. The object actually has both properties, but of the two, only **myProperty01** is an **own** property. And yes, **own** is a technical term.

Interestingly, and somewhat mysteriously from my point of view, our for loop returns the same output whether or not I call **hasOwnProperty**.

###Property Attributes

Each property can be, in some circumstances:

- Enumerable (Can be discovered by enumeration with **for x in obj**)
- Configurable (Can be deleted)
- Writable (ReadWrite vs ReadOnly)

You can use getOwnPropertyDescriptor to explore the attributes of a property:

    Object.getOwnPropertyDescriptor([object Name], [property Name])
    
For example:

    Object.getOwnPropertyDescriptor(myObject, propName);
    
To see the method in action, let's return to this simple object:

```
    var myObject = {
        myProperty01: 12,
        myProperty02: 4,
        addProperties: function() {
            'use strict';
            return this.myProperty01 + this.myProperty02;
        },
        multiplyProperties: function() {
            'use strict';
            return this.myProperty01 * this.myProperty02;
        }    
    };
```

Let's create a simple method that will display some text both in an HTML page and at the console:

```
    var display = function(value) {
        console.log(value);
        $("#debug").append('<li>' + value + '</li>');
    };
```

Now let's explore the descriptor for each of myObject's properties:

```
    var getPropertyDescriptor = function(propName) {
        var descriptor = Object.getOwnPropertyDescriptor(myObject, propName);
        var description = JSON.stringify(descriptor);
        display(description);
    };
    
    var getPropertyIsEnumerable = function(propName) {
        var isEnumerable = myObject.propertyIsEnumerable(propName) ? "true" : "false";
        display("enumerable: " + isEnumerable);
    };
    
    $(document).ready(function() {
        display(myObject.multiplyProperties());
        var keys = Object.keys(myObject);
        for (var i = 0; i < keys.length; i++) {
            var propName = keys[i];
            display(propName);
            getPropertyDescriptor(propName);
            getPropertyIsEnumerable(propName);
        }
    });
```

Notice how we get the list of properties on the object:

    var keys = Object.keys(myObject);
    
The call to **Object.keys** returns a list of all the properties on **myObject**.

The key call here is to **getOwnPropertyDescriptor**. However, I also call **propertyIsEnumerable** just so you can see that the method is available. Here is the output:

    48 
    myProperty01 
        {"value":12,"writable":true,"enumerable":true,"configurable":true} 
        enumerable: true 
    myProperty02 
        {"value":4,"writable":true,"enumerable":true,"configurable":true} 
        enumerable: true 
    addProperties 
        {"writable":true,"enumerable":true,"configurable":true} 
        enumerable: true 
    multiplyProperties 
        {"writable":true,"enumerable":true,"configurable":true} 
        enumerable: true 

This example is [available in JsObjects][AddPropDesc].

[AddPropDesc]: https://github.com/charliecalvert/JsObjects/blob/master/JavaScript/Objects/ObjectDemo01/ObjectDemo01.js

##DefineProperty

The **defineProperty** method is a fancy version of a standard JavaScript property. Here is what we normally do:

```
foo.myProperty = 3;
```

By using **defineProperty** we get what we have above, plus some additional features such as **eumerable** and **configurable**. You can also make a property read only.

Here is how to expose a readonly property called **length**:

```
function SimpleQueue() {
	dataStore = [];
	
	Object.defineProperty(this, "length", {
		get: function() {
	            return dataStore.length;
	        },
	        enumerable: true,
	        configurable: true
	});
	    
    	SimpleQueue.prototype.enqueue = function() {
        etc...
```

After adding the **length** property, you can now access it in your tests like this:

   var len = simpleQueue.length;  
    for (var i = 0; i < len; i++) {
    	simpleQueue.dequeue();
    }

In the code shown above, we use a relatively new feature of JavaScript called a [property][defprop]. There are several ways to use properties. In this case we define a read-only property implemented primarily in the **get** function. If you want to jump ahead and see what else can be done, you can visit the [Properties][props] folder in JsObjects.

[props]: https://github.com/charliecalvert/JsObjects/tree/master/JavaScript/Properties
[defprop]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty

By the way, the code shown above works exactly the same way if you are using the Modular pattern:

    var SimpleQueue = (function() {
    	
    	var dataStore = null;
    	
    	function SimpleQueue() {
    		dataStore = [];
    		
    		Object.defineProperty(this, "length", {
    	        get: function() {
    	            return dataStore.length;
    	        },
    	        enumerable: true,
    	        configurable: true
    	    });
    	}
    
    	SimpleQueue.prototype.enqueue = function() {
        etc...
	  
My tests look exactly the same whether I use a standard constructor function or the modular pattern. Though we normally try to avoid **this**, creating properties in a constructor is one place where it is relatively safe to use **this**.)

In a queue, there are other places, such as **back** and **front**, where you could use properties. Doing so is optional, but if you want to learn a little more now, rather than later, then go ahead....

Newcomers to JavaScript: Don't worry too much about the Modular pattern unless you are comfortable with it. The main thing for you here is that there are several tips as to how to put together your **queue** class.

  
## Methods

A more indepth discussion of methods will be added here in the future.

###Use Strict and Methods

In the following example, we add the words 'use strict'; to a function:

    var myObject = {    
        myProperty01: 12,
        myProperty02: 4,
        myFunction: function() {
            'use strict'; 
            return this.myProperty01 + this.myProperty02; 
        }                   
    };

This object has two properties and one function. The function adds the
two properties together and returns the result.

By adding 'use strict' we force the JavaScript language to reject some 
coding conventions that worked in the past. The general idea is to remove 
features from the language that have not proved to be useful. If you define 
strict, then any attempt to use those features will raise an error. In the 
future, it is likely that strict will be turned on by default. Strict goes a 
long way toward mitigating some of the most egregious problems inherent in 
the poorly designed JavaScript architecture.

In particular, it used to be legal to declare a variable without using the
keyword **var**:

```
  myVariable = 3; // Bad
  var myVariable = 3; // Good
```

Omitting **var** will throw an error when **strict** is turned on. This
and other features of **strict** are designed to keep you from accessing the 
global object unnecessarily.

Strict mode also throws exceptions in cases that would otherwise fail 
silently. For instance, if you try to change a property that has its 
writable attribute set to false.

Strict will also usually keep you from using **eval** or even including the word
in your code.

Another old JavaScript feature that goes away in strict mode is **with**.

Here are some other, less important, benefits of strict mode:

-   It introduces some optimizations
-   It prevents you from employing syntax that is likely to conflict
    with a future version of the language that has not been implemented
    yet.

Public and Private Variables
----------------------------

Here are a few comments on public and private variables in objects:

    var Point = function (x1, y1) {
        'use strict';

        // Private variables
        var x = x1;
        var y = y1;

        // private method
        function bar() { return "Snake"; };

        // public methods
        this.hiss = function () { return "Hiss " + bar(); };
        this.add = function () {
            return x + y;
        };

    };

    // Public method

    window.onload = function () {
        'use strict';
        var el = document.getElementById('content');
        var el2 = document.getElementById('content2');
        var point = new Point(3, 4);    
        el.innerHTML = point.add();    
        el2.innerHTML = point.hiss();
    };

In this code x and y are private variables. Here is how the code would
look if we wanted to work with public variables:

    var Point = function (x1, y1) {
        'use strict';

        // Public variables
        this.x = x1;
        this.y = y1;

        // private method
        function bar() { return "Snake"; };

        // public methods
        this.hiss = function () { return "Hiss " + bar(); };
        this.add = function () {
            return this.x + this.y;
        };

    };

    window.onload = function () {
        'use strict';
        var el = document.getElementById('content');
        var el2 = document.getElementById('content2');
        var point = new Point(3, 4);
        alert(point.x);
        el.innerHTML = point.add();    
        el2.innerHTML = point.hiss();
    };

Notice that in this new version, we had to change the add function to
use this.x and this.y rather than the bare x and y. We can further
modify the code to declare the **add** method using prototype:

    var Point = function (x1, y1) {
        'use strict';

        // Public variables
        this.x = x1;
        this.y = y1;

        // private method
        function bar() { return "Snake"; };

        // public methods
        this.hiss = function () { return "Hiss " + bar(); }

    };

    // Public method
    Point.prototype.add = function () {
        'use strict';
        return this.x + this.y;
    };

    window.onload = function () {
        'use strict';
        var el = document.getElementById('content');
        var el2 = document.getElementById('content2');
        var point = new Point(3, 4);    
        el.innerHTML = point.add();    
        el2.innerHTML = point.hiss();
    };

This would not have worked had the variables x and y been private. In
that case, the add method would not have been able to access the private
variables x and y. It can, however, access the public properties this.x
and this.y.

Share Data Between Objects
--------------------------

Suppose you have two variables called playerX and playerY that you
want two objects to share. One way to handle the situation is to declare
a single object with two properties called **playerX** and **playerY**. You
can then share the object between the two objects. Changes made to the
shared object will be seen by both objects that share the data.

Consider this object:

```
ELF.own.Player = (function() {
	'use strict';
	var that = {};
	that.playerX = 1;
	that.playerY = 2;

	// Constructor
	function Player() {
		new ELF.own.ShowPlayer(that);
		$('#buttonChangePlayer').click(changePlayer);
	}

	var changePlayer = function() {
		that.playerX += 1;
		that.playerY += 2;
	};

	return Player;
})();
```

And here is the object that wants to consume playerX and playerY:

```
var ELF = {};
ELF.own = {};

ELF.own.ShowPlayer = (function() { 'use strict';

	var sharedData = null;

	function ShowPlayer(initData) {
		sharedData = initData;
		$('#buttonShowPlayer').click(showPlayerXY);
	}

	var showPlayerXY = function() {
		$('#test01').html('X = ' + sharedData.playerX + ' Y = ' + sharedData.playerY);
	};

	return ShowPlayer;
})();
```

In the first object I declare the data to be shared:

```
	var that = {};
	that.playerX = 1;
	that.playerY = 2;
```

Then I share the data with the second object when the second object is created:

```
	new ELF.own.ShowPlayer(that);
```

You can make the variable passed to the second object global within that second 
object:

```
	var sharedData = null;

	// Constructor
	function ShowPlayer(initData) {
		sharedData = initData;
	}
```

Now any changes made to that.playerX by either object will be seen by both 
objects. In other words, it is passed by reference, not by value. The method
that changes the data is called **changePlayer**, and the method that detects
the change is called **showPlayerXY**.

To see this in practice, look at:

	/JsObjects/JavaScripts/Objects/ShareVariables01


##Links

- [JavaScript Objects Overview][1]


  [1]: http://bjorn.tipling.com/advanced-objects-in-javascript