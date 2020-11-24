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
* [Node](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Node): [Text](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Text-and-DOM.Comment#class-text-extends-node---text-nodes) and [Comment](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Text-and-DOM.Comment#class-comment-extends-node---comment-nodes)
* [Event](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Event)

#### Sciter specific objects

* [Window](https://github.com/c-smile/sciter-js-sdk/wiki/Window) - desktop window defined by HTML loaded in it. 

#### Sciter specific modules

* [sciter](https://github.com/c-smile/sciter-js-sdk/wiki/Module-sciter) - Sciter's general methods.
* [sys](https://github.com/c-smile/sciter-js-sdk/wiki/Module-sys) - System, File system and communication primitives.
* [env](https://github.com/c-smile/sciter-js-sdk/wiki/Module-env) - Running environment primitives.
* [bjson](https://github.com/c-smile/sciter-js-sdk/wiki/Mpdule-bjson) - "binary JSON".

