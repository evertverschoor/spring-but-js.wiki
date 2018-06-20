# @Component, @Service, @Repository, @RestController and @Configuration
All these annotations do the same thing. Except `@RestController`, which does additional things. Any of these annotations above a function expression will turn that into a component. Any component can be injected using `@Autowired`.

``` javascript
'@Component'
function SampleComponent() {
    
    this.getHello = function() {
        return 'Hello from SampleComponent!';
    }
}

'@RestController'
function SampleController() {

    let sampleComponent;

    '@Autowired'
    this.setSampleComponent = function(_sampleComponent) {
        sampleComponent = _sampleComponent;
    }
    
    '@RequestMapping("/")'
    this.handleGetIndex = function(req, res) {
        res.send(sampleComponent.getHello());
    }
}
```

In the above example, both `SampleComponent` and `SampleController` have become available beans that can be autowired.

# @Autowired
The `@Autowired` annotation instructs the SpringButJs dependency injection container to inject a certain dependency, which dependency is injected depends on the usage. The following is an example of different kinds of `@Autowired` usage, and which dependenies are (attempted to be) injected. Note that component and bean identifiers are case insensitive.

``` javascript
'@Service'
function SampleService() {

    '@Bean' // Registers identifier "samplebean" as "SampleBean".
    this.sampleBean = function() {
        return 'SampleBean';
    }

    let sampleVariable;

    '@Autowired' // Resolves to: samplebean
    this.setSampleVariable = function(sampleBean) {
        sampleVariable = sampleBean;
    }
    
    '@Autowired("SaMpLeBeAn")' // Resolves to: samplebean
    this.setSampleVariable2 = function(whatever) {
        sampleVariable = whatever;
    }
    
    // This does resolve to "samplebean" because underscores are allowed as the first character.
    // BUT! This will not work because sampleVariable3 is a private member!
    '@Autowired("_samplebean")'
    let sampleVariable3;
    
    // This resolves the first parameter as "samplebean", but 
    // throws an exception for the second and third because they do not exist.
    '@Autowired' 
    this.setManySampleVariables = function(sampleBean, sampleBean2, sampleBean3) {
        
    }
    
    // This resolves to "samplebean" three times.
    // The maximum number of parameters @Autowired can provide is 10.
    '@Autowired("sampleBean", "sampleBean", "sampleBean")' 
    this.setManySampleVariables = function(sampleBean, sampleBean2, sampleBean3) {
        return 0;
    }
    
    // This registers identifier "othersamplebean" as "OtherSampleBean".
    // Bean declarations can also have existing components or beans injected,
    // BUT! There is usually no guarantee that a requested bean already exists.
    // SampleBean is always created before OtherSampleBean because they are in the 
    // same file, but across files results are unpredictable. Only components
    // can be guaranteed to already be available on bean creation.
    '@Bean("OtherSampleBean") '
    this.getOtherSampleBean = function(sampleBean) {
        return 'OtherSampleBean';
    }
}
```