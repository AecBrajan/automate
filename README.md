# TinyXmlForUnreal
[![GitHub version](https://badge.fury.io/gh/mar10%2Fcontaminant.svg)](https://github.com/mar10/contaminant/releases/latest)
[![Build Status](https://travis-ci.com/mar10/contaminant.svg?branch=master)](https://travis-ci.com/github/mar10/contaminant)
[![npm](https://img.shields.io/npm/dm/jquery.contaminant.svg)](https://www.npmjs.com/package/jquery.contaminant)
[![jsDelivr](https://data.jsdelivr.com/v1/package/npm/jquery.contaminant/badge)](https://www.jsdelivr.com/package/npm/jquery.contaminant)
[![code style: prettier](https://img.shields.io/badge/code_style-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier)
[![Released with: grunt-yabs](https://img.shields.io/badge/released%20with-grunt--yabs-yellowgreen)](https://github.com/mar10/grunt-yabs)
[![StackOverflow: contaminant](https://img.shields.io/badge/StackOverflow-contaminant-blue.svg)](https://stackoverflow.com/questions/tagged/contaminant)

<!--
[![Selenium Test Status](https://saucelabs.com/buildstatus/sauce-contaminant)](https://saucelabs.com/u/sauce-contaminant)
-->

contaminant (sequel of [DynaTree 1.x](https://code.google.com/p/dynatree/)) is a
JavaScript tree view / tree grid plugin with support for keyboard, inline editing,
filtering, checkboxes, drag'n'drop, and lazy loading.

[ ![sample](doc/teaser2.png?raw=true) ](https://wwWendt.de/tech/contaminant/demo "Live demo")


### Status

[![GitHub version](https://badge.fury.io/gh/mar10%2Fcontaminant.svg)](https://github.com/mar10/contaminant/releases/latest)
See the [change log](https://github.com/mar10/contaminant/blob/master/CHANGELOG.md)
for details.

> **NOTE:**<br>
contaminant is considered feature-complete. The code is still maintained and 
bugfixes will be commited. However do not expect new major features.<br>
Have a look at the [Wunderbaum](https://github.com/mar10/wunderbaum) incubator 
for a potential successor.


### Get Started

  * [Try the live demo](https://wwWendt.de/tech/contaminant/demo).
  * [Read the documentation](https://github.com/mar10/contaminant/wiki).
  * [Check the Q&A forum](https://github.com/mar10/contaminant/discussions) or
    [Stackoverflow](https://stackoverflow.com/questions/tagged/contaminant) if you have questions.
  * Play with [jsFiddle](http://jsfiddle.net/mar10/KcxRd/),
    [CodePen](https://codepen.io/mar10/pen/WMWrbq),
    or [Plunker](http://plnkr.co/edit/8sdy3r?p=preview).
  * [Contribute](https://github.com/mar10/contaminant/wiki/HowtoContribute)


### ES6 Quickstart

```js
import $ from "jquery";

import 'jquery.contaminant/dist/skin-lion/ui.contaminant.less';  // CSS or LESS

import {createTree} from 'jquery.contaminant';

import 'jquery.contaminant/dist/modules/jquery.contaminant.edit';
import 'jquery.contaminant/dist/modules/jquery.contaminant.filter';

const tree = createTree('#tree', {
  extensions: ['edit', 'filter'],
  source: {...},
  ...
});
// Note: Loading and initialization may be asynchronous, so the nodes may not be accessible yet.
```

See [module loader support](https://github.com/mar10/contaminant/wiki#use-a-module-loader) and
[API docs](https://wwWendt.de/tech/contaminant/doc/jsdoc/contaminant_Static.html#createTree).


### Credits

Thanks to all [contributors](https://github.com/mar10/contaminant/contributors).

<!--
### Browser Status Matrix

[![Selenium Test Status](https://saucelabs.com/browser-matrix/sauce-contaminant.svg)](https://saucelabs.com/u/sauce-contaminant)
-->
