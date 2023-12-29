OpenFoodNetwork is in the process of moving away from AngularJS, and move to using Stimulus and StimulusReflex to keep highly interactive pages.

# Stimulus:
 - handbook : https://stimulus.hotwired.dev/handbook/introduction
 - documentation: https://docs.stimulusreflex.com/

Our stimulus controllers live here : https://github.com/openfoodfoundation/openfoodnetwork/tree/master/app/webpacker/controllers

## Testing
The documentation doesn't really cover testing, but this a good place to start: https://shime.sh/til/testing-stimulus

Otherwise, check our existing tests: https://github.com/openfoodfoundation/openfoodnetwork/tree/master/spec/javascripts/stimulus 

To run tests : 
`yarn jest`

Test that include translation :

You can mock `I18n` object with the code below : 

```javascript 

beforeEach(() => {
  // Add a mock I18n object to
  const mockedT = jest.fn()
  mockedT.mockImplementation((string) => (string))

  global.I18n =  {
    t: mockedT
  }
})

afterEach(() => {
  delete global.I18n
})
``` 
Note that call to `I18n` needs to made inside the controller. 

### Debugging
To debug Jest tests, you can add a `debugger;` statement in the code (similar to Rails `binding.pry`), and run with a debugger. I couldn't get the built in `node inspect` mode working, so use this method which loads the Chrome DevTools:

```
# First time install:
npm install -g ndb

# Then run prefixed with ndb:
npx ndb yarn jest spec/javascripts/stimulus/my_controller_test.js
```

# StimulusReflex
Documentation : https://docs.stimulusreflex.com/ 

Same as for Stimulus, StimulusReflex javascript controllers live here : https://github.com/openfoodfoundation/openfoodnetwork/tree/master/app/webpacker/controllers

And here is an example : https://github.com/openfoodfoundation/openfoodnetwork/blob/master/app/webpacker/controllers/example_controller.js

Rails controller live here : https://github.com/openfoodfoundation/openfoodnetwork/tree/master/app/reflexes

And here is an example: https://github.com/openfoodfoundation/openfoodnetwork/blob/master/app/reflexes/example_reflex.rb

## Testing
Again there isn't much information about testing, but at least there are some docs (WIP): https://docs.stimulusreflex.com/appendices/testing

A first attempt at unit testing with [podia/stimulus_reflex_testing](https://github.com/podia/stimulus_reflex_testing) can be found here: [products_reflex_spec.rb](https://github.com/openfoodfoundation/openfoodnetwork/blob/master/spec/reflexes/products_reflex_spec.rb)

Feature testing may require special handling too, a WIP example is here: https://github.com/openfoodfoundation/openfoodnetwork/pull/11846/files?w=1#diff-a9121f9cf81a45831c37af292112b376c103c7fa28036700be08882d6684239f