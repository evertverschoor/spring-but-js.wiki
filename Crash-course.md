# Component scanning
SpringButJs works by scanning a given directory for components and parsing annotations. Instead of using `require()` to link to other modules, SpringButJs scans a directory for components in order to create injectable beans that can be used in other such components. The following sample scans a directory called `/src` for components:

``` javascript
const SpringButJs = require('spring-but-js');
SpringButJs.scanComponents('/src', process.argv).then(() => {
    console.log('Component scan finished!');
});
```

# Dependency injection
Given that the directory `/src` contains the following file:

``` javascript
'@Component'
function SampleComponent() {}
```

A bean called `samplecomponent` of type `SampleComponent` would be created that can be injected using `@Autowired` like so:

``` javascript
// Injection based on variable name
'@Autowired'
this.sampleComponent = null;

// Injection based on annotation parameter
'@Autowired("SampleComponent")'
this.someVariable = null;
```

Only publicly accessible members can be autowired directly. Setter functions can also be autowired, this sets them up to be called with the appropriate dependencies based on argument names or explicit names:

``` javascript
'@Autowired'
this.setSampleComponent = function(_sampleComponent) {
    // Bean names can be prefixed with _ to 
    // avoid ambiguous variable names
    console.log(_sampleComponent); 
}

'@Autowired("SampleComponent")'
this.setSampleComponent = function(whatever) {
    // Up to 10 arguments can be autowired per function like this
    console.log(whatever);
}
```

The annotations `@Component`, `@Service`, `@Repository` and `@Configuration` are all synonyms of each other, they are simply syntactic sugar. Any function expression that is annotated with one of these gets registered as a bean: a singleton object that is injectable. Custom values can also be defined as beans:

``` javascript
'@Configuration'
function SampleConfiguration() {

    // Definition based on variable name
    '@Bean'
    this.sampleBean = function() {
        return 10;
    }
    
    // Definition based on annotation parameter
    '@Bean("SampleBean")'
    this.getSampleBean = function() {
        return 10;
    }
}

'@Service'
function SampleService() {

    '@Autowired'
    this.setSampleBean = function(sampleBean) {
        console.log(sampleBean); // 10
    }
}
```

Bean names are case insensitive, the code above would not actually run because two beans with the same name are being defined! Also, don't define more than one `@Component` in a single file, that won't work either!

Beans are typically defined in a `@Configuration`, and `@PostConstruct` annotates a function to be called when a component is first created.

# NPM dependencies
Instead of using `require()`, dependencies can be `@Autowired`:
```
npm install lodash --save
```

``` javascript
'@Component'
function SampleComponent() {
    
    '@Autowired("lodash")'
    this.sampleFunction = function(_) {
        _.compact([0, 1, false, 2, '', 3]);
    }
}
```

# REST endpoints
A `@RestController` is used to define REST endpoints:

``` javascript
'@RestController'
'@RequestMapping("/elephants")'
function ElephantController() {
    
    '@RequestMapping("/")'
    this.getElephants = function(req, res) { // <- ExpressJS request handler
        res.send('[]');
    }
}
```

Now the following call can be done:

```
GET http://localhost/elephants => 200: '[]'
```

`@RequestMapping` over a controller defines the base URL for all handlers inside of it. It is optional, too. 

``` javascript
'@RestController'
function ElephantController() {
    
    '@RequestMapping("/elephants")' // <- Automatically maps to GET
    this.getElephants = function(req, res) {
        res.send('[]');
    }
    
    '@RequestMapping("/elephants", "POST")' // <- Maps to POST
    this.addElephant = function(req, res) {
        res.send('Created');
    }
}
```

By default, `@RequestMapping` maps to GET, any other HTTP method can be specified instead.

```
GET  http://localhost/elephants => 200: '[]'
POST http://localhost/elephants => 200: 'Created'
```

Serve static content by using the built-in Express beans.

``` javascript
'@Configuration'
function StaticConfiguration() {

    '@Autowired'
    this.configureStaticContent = function(app, express) {
        app.use(express.static('public_html'));
    }
}
```

# Manually inject beans
``` javascript
const SpringButJs = require('spring-but-js');
SpringButJs.scanComponents('/src', process.argv).then(() => {
    // After the scan finishes you can be sure that all beans actually exist
    SpringButJs.inject('SampleComponent').sampleFunction();
});
```

# Profiles
Profiles make beans only register when that profile is active.
``` javascript
'@Profile("test")'
'@Configuration'
function TestConfiguration() {
    
    '@Bean("SampleBean")'
    this.getSampleBean = function() {
        return 'Test';
    }
}

'@Profile("prod")'
'@Configuration'
function TestConfiguration() {
    
    '@Bean("SampleBean")'
    this.getSampleBean = function() {
        return 'Prod';
    }
}
```

If we run:
```
node index.js --profile=test
```

with

``` javascript
const SpringButJs = require('spring-but-js');
SpringButJs.scanComponents('/src', process.argv).then(() => { 
    // ^ notice we pass the command line arguments to scanComponents()
    console.log(SpringButJs.inject('SampleBean'));
});
```

the output will be:
```
Test
```

Alternatively, without command line arguments:
``` javascript
const SpringButJs = require('spring-but-js');

SpringButJs.setProfile('prod');
SpringButJs.scanComponents('/src').then(() => {
    console.log(SpringButJs.inject('SampleBean'));
});
```

gives:

```
Prod
```

And lastly:

``` javascript
'@Profile("!prod")'
'@Configuration'
function TestConfiguration() {
    
    '@Bean("SampleBean")'
    this.getSampleBean = function() {
        return 'Prod';
    }
}
```

The notation `!prod` only runs the component if the profile is not `prod`. Keep in mind the profile can only be set once before the component scan happens, and cannot be changed during runtime.

# Configuring the web server
``` javascript
const SpringButJs = require('spring-but-js');

// Change the port from a random one to 80
SpringButJs.setPort(80); 

// Open the browser after launching all endpoints
SpringButJs.scanComponents('/src').then(SpringButJs.openBrowser); 
```

# Making testable components
Consider the following .JS file `src/my-component.js`:

``` javascript
'@Component'
function MyComponent() {

    let myDependency;
    
    '@Autowired'
    this.setMyDependency = function(_myDependency) {
        myDependency = _myDependency;
    }

    this.myFunction = function() {
        return myDependency.doThing();
    }
}

// Add this line to make this a valid NodeJS module
module.exports = MyComponent; 
```

And its test `src/my-component.spec.js` ...

``` javascript
const MyComponent = require('./my-component.js');

describe('myFunction()', () => {
    it('should call myDependency.doThing()', () => {
        let myComponent = new MyComponent();
        let myDependencyMock = {
            doThing: () => 10
        }

        myComponent.setMyDependency(myDependencyMock);
        expect(myComponent.myFunction()).toEqual(10);
    });
});
```