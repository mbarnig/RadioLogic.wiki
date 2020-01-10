# User Interface Frameworks

Most of the user interface frameworks refer to Javascript, a few ones to Cascading Style Sheets (CSS). 

## Javascript Frameworks

There are hundreds of javascript frameworks to create user interfaces. The frameworks related to Orthanc are presented in this chapter.

### jQuery
[jQuery](https://jquery.com) is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and HTTP requests much simpler with an easy-to-use API that works across a multitude of browsers. [jQuery](https://en.wikipedia.org/wiki/JQuery) was launched in August 2006 and is currently used by 73% of the 10 millions most popular websites. It is maintained by the [jQuery Project Team](https://jquery.org/team/). More and more developers consider jQuery actually as obsolete.

The current version is 3.4.1 released in May 2019.

### jQuery Mobile
[jQuery Mobile](https://jquerymobile.com) is a touch-optimized web framework based on jQuery. It's a HTML5-based user interface system designed to make responsive web sites and apps that are accessible on all smartphone, tablet and desktop devices. [jQuery Mobile](https://en.wikipedia.org/wiki/JQuery_Mobile) was launched by the jQuery Team in October 2010.

The current version is 1.4.5 (based on jQuery 1.8 - 1.11/2.1), released in 2014. RadioLogicCreator uses jQuery Mobile version 1.4.5 with jQuery 1.11.1.

### Vue.js
[Vue.js](https://vuejs.org) is a progressive framework for building user interfaces. Unlike other monolithic frameworks, Vue is designed from the ground up to be incrementally adoptable. The core library is focused on the view layer only, and is easy to pick up and integrate with other libraries or existing projects.

[Vue.js](https://en.wikipedia.org/wiki/Vue.js) was created in February 2014 by [Evan You](https://github.com/yyx990803/). The current version is 2.6, released in February 2019.

Vue.js is a very powerful tool with a small size, a good documentation and it's quite easy to understand. It became very popular among developers in the last years. In many cases it can replace Angular, Ember and React.

Vue.js is used in recent Orthanc plugins, for example in [Orthanc-Dicomweb](https://bitbucket.org/sjodogne/orthanc-dicomweb/src/default/).

### Angular, Ember & React 

The three frameworks Angular, Ember and React are today the heavy power tools to create multi-functional, responsive and scalable web applications.

[Angular.js](https://angularjs.org) was released in 2010. It's usually used for single web page applications and it's mainly maintained by Google. [Angular.js](https://en.wikipedia.org/wiki/AngularJS) is easy to learn, to use, to test and it is well documented.

[React.js](https://reactjs.org) is an open-source Javascript library developed by Facebook. It was first released in May 2013. It stands behind the user interface of Facebook and Instagram. It has proven it's efficiency for dynamic large-scale projects with high traffic. [React.js](https://en.wikipedia.org/wiki/React_(web_framework)) is way ahead to the other frameworks due to its significant performance and has the fastest growing developer community. It's however difficult for beginners and lacks documentation. The current version is 16.12.0, released in November 2019.

[Ember.js](https://emberjs.com) targets the best features of Angular.js and React.js. It is the heaviest of the framework and it has a smaller community. [Ember.js](https://en.wikipedia.org/wiki/Ember.js) is promoted as `framework for ambitious web developers`. It was first released in December 2011. The current version is 3.15.0, released in December 2019.

React.js is used by the [Cornerstone viewport](https://github.com/cornerstonejs/react-cornerstone-viewport) and by the DICOM [OHIF viewer](https://viewer.ohif.org). Both projects are related to Orthanc.

## CSS Frameworks
If you google for CSS frameworks, you will find numerous websites publishing lists with the best CSS frameworks for 2019 or 2020. `Bootstrap` ranges always on top.

### Bootstrap
[Bootstrap](https://getbootstrap.com/) is an open source toolkit for developing with HTML, CSS, and JS. It allows to quickly prototype ideas or to build entire apps with Bootstrap's Sass variables and mixins, responsive grid system, extensive prebuilt components, and powerful plugins built on jQuery. 

[Bootstrap](https://en.wikipedia.org/wiki/Bootstrap_(front-end_framework)) was first released in August 2011. The current version is 4.4.1, released in November 2019. Bootstrap is used in recent Orthanc plugins, for example in [Orthanc-Dicomweb](https://bitbucket.org/sjodogne/orthanc-dicomweb/src/default/).

## WebAssembly
[WebAssembly](https://webassembly.org/) (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable target for compilation of high-level languages like C/C++/Rust, enabling deployment on the web for client and server applications.

[WebAssembly](https://en.wikipedia.org/wiki/WebAssembly) became a [W3C recommendation](https://www.w3.org/TR/wasm-core-1/) on December 05, 2019. Alongside HTML, CSS, and JavaScript, it is the fourth language to run natively in browsers. In order to use Wasm, the [Emscripten SDK](https://en.wikipedia.org/wiki/Emscripten) is used to compile C++ source code into a binary file which runs in the same sandbox as regular JavaScript code. The W3C maintains the Wasm standard with contributions from Mozilla, Microsoft, Google, and Apple.

Orthanc uses WebAssembly in the [Stone of Orthanc](https://www.orthanc-server.com/static.php?page=stone) project. [Osimis](https://www.osimis.io/en/) provides an [online demo](https://www.orthanc-server.com/external/wasm-dicom-parser/) to parse a DICOM file with DCMTK using WebAssembly.

## Links

* [React vs Angular vs Ember vs Vue: Which is the best Javascript Framework?](https://www.apptunix.com/blog/react-vs-angular-vs-ember-vs-vue-best-javascript-framework/), by AppTunix
* [10 best CSS frameworks in 2020](https://www.creativebloq.com/features/best-css-frameworks), by Louis Lazaris
* [Bootstrap](https://getbootstrap.com/docs/4.3/getting-started/introduction/), by Bootstrap



