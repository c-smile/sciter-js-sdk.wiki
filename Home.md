# Sciter.JS

### DOM and Runtime implementation status

#### global methods

* `console.log()`
* `setTimeout(func,milliseconds)`
* `clearTimeout(tid)`
* `setInterval(func,milliseconds)`
* `clearInterval(iid)`
* `requestAnimationFrame(func): aid`
* `cancelAnimationFrame(aid)`
* `globalThis` that is aliased as `window`
* `fetch` - [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

#### Standard DOM objects

* [Document](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Document)
* [Element](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Element)
* [Node](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Node)
* [Event](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Event)

#### Sciter specific objects

* [Window](https://github.com/c-smile/sciter-js-sdk/wiki/Window) - desktop window defined by HTML loaded in it. 

#### Sciter specific modules

* [sciter](https://github.com/c-smile/sciter-js-sdk/wiki/sciter.module) - Sciter's general methods.
* [sys](https://github.com/c-smile/sciter-js-sdk/wiki/sys.module) - System, File system and communication primitives.
* [env](https://github.com/c-smile/sciter-js-sdk/wiki/env.module) - Running environment primitives.
* [bjson](https://github.com/c-smile/sciter-js-sdk/wiki/bjson.module) - "binary JSON".

