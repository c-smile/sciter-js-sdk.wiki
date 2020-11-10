
class Element extends Node and so all its methods are available on element

#### Properties:

* `element.className`
* `element.id`
* `element.tagName`
* `element.innerHTML`
* `element.outerHTML`
* `element.innerText`
* `element.firstElementChild`
* `element.lastElementChild`
* `element.nextElementSibling`
* `element.previousElementSibling`
* `element.value`
* `element.style` - returns reference to [Element.Style](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Element.Style) class.
* `element.state` - returns reference to [Element.State](https://github.com/c-smile/sciter-js-sdk/wiki/DOM.Element.State) class (Sciter.JS specific).

#### Methods:

* `element.appendChild(node)`
* `element.insertBefore(node, refNode)`
* `element.insertAfter(node, refNode)`
* `element.removeChild(node)`
* `element.replaceChild(newNode,oldNode)`
* `element.insertAdjacentHTML(where, html)`
* `element.querySelector(selector)`
* `element.querySelectorAll(selector)`
* `element.addEventListener(...)`
* `element.getAttribute()`
* `element.getAttributeNames()`
* `element.removeAttribute()`
* `element.setAttribute()`

#### Methods (Sciter.JS specific):

* `element.on(eventname: string, [selector: string,] handler: function): Element`

  jQuery style event subscription:
  
  * eventname may start with `^` for handling events in capturing phase;
  * eventname may contain namespace part: `"click.myns"` ;
  * the handler is called with `this` set to element matching the selector;
  * the method returns element itself allowing to chain `on` calls;

* `element.off(eventname: string): Element`

  Unsubscribe event handlers either by name  `"click"` or by namespace `".myns"`.

* `element.off(handler: function): Element`
  
  Unsubscribe event handlers by function reference;

