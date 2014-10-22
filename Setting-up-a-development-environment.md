If you have [nodeJS installed already](https://github.com/times/axisJS/wiki/About-Yeoman-and-%60generator-angular%60#installing-nodejs), getting up and running with axisJS is a snap:

`$ git clone https://github.com/times/axisJS`
`$ cd axisJS`
`$ npm install`
`$ bower install`

This will allow you to run all the tests, build a distributable version, lint the code and a bunch of other stuff.

You may need to also install `grunt-cli` and `bower`:

`$ npm install -g grunt-cli bower`

## Common tasks

+ Run local development server on port 9001
  + `$ grunt serve`
+ Run automated tests
  + `$ grunt test`
+ Build optimised version into `dist`
  + `$ grunt build`

For more information, please see [[Application structure]].