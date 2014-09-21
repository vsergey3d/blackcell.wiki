The project is using [NodeJS](http://nodejs.org/) and [Grunt](http://gruntjs.com) build system.

### Install

Install grunt-cli globally

    $ npm install -g grunt-cli

Install grunt and all grunt plugins listed in <package.json>

    $ npm install

### Tasks

Lint the files

    $ grunt lint

Concatenate the files

    $ grunt concat

Minify the files

    $ grunt min

Run the tests and build code coverage

    $ grunt test

Build documentation

    $ grunt doc

### Aliases

lint + test + concat + min + doc

    $ grunt
    $ grunt default

lint + concat

    $ grunt dev

### Modules

By default, all modules included to the build, but you can manually specify a module

    $ grunt default:math

 or a list of modules

    $ grunt test:math+render