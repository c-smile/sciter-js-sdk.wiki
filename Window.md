Instances of the Window class represent desktop windows.

`Window.this` is a reference to current window object - instance of Window class where HTML document is loaded.

#### contructor:

* `new Window {params}`

  where `params` is an object with the fields:

  * `params.type` - optional, is one of:

    * `Window.POPUP_WINDOW`
    * `Window.TOOL_WINDOW`
    * `Window.CHILD_WINDOW`
    * `Window.FRAME_WINDOW` - default window type
    * `Window.DIALOG_WINDOW`

  * `params.parent` : Window - optional, instance of parent (owner window). When owner will be closed or minimized this window will be closed/minimized too.
  * `params.caption` : string - optional, window caption (or title).
  * `params.x` : integer - optional, screen pixels, horizontal position of the window on screen;
  * `params.y` : integer - optional, screen pixels, vertical position of the window from the top of the screen;
  * `params.width` : integer - screen pixels, window width;
  * `params.height` : integer - screen pixels, window height;
  * `params.client` : true | false - if `true` then x,y,w,h are coordinates of desired window client box on the screen;
  * `params.alignment` : 1..9 - optional, alignment of the window on monitor, if -1..-9 and parent is provided then it aligns the window against parent window.
  * `params.screen` : integer - optional, number of monitor on multi-home systems.

#### properties:
 
  * `window.state` - read/write, one of:
    * `Window.WINDOW_SHOWN`
    * `Window.WINDOW_MINIMIZED`
    * `Window.WINDOW_MAXIMIZED`
    * `Window.WINDOW_FULL_SCREEN`
    * `Window.WINDOW_HIDDEN`
  * `window.graphicsBackend` - reports current graphics backend used: "direct2d", "Skia/OpenGL", etc. 
  * `window.minSize = [w,h]` - set minimal size of resizable window. 
  * `window.maxSize = [w,h]` - set maximum size of resizable window.

#### methods:

  * `window.move(x,y [,width, height [, "client" ]])` - move/size window;
  * `window.close([value])` - request to close the window, the value is a return value used in modal dialogs;
  * `window.selectFile(...)` - file open/save dialog, TBD;
  * `window.selectFolder(...)` - folder open dialog, TBD;
  * `window.mediaVar(varname[,value])` - gets/sets media variable that can be used in CSS as `@media varname {...}`
  * `window.mediaVars([values:object])` - gets/sets media variables. 
  * `window.addEventHandler("eventname", handler)` - subscribe to window related events 
  * `window.on("eventname", handler)` - subscribe to window related events 
  * `window.off("eventname" | handler)` - unsubscribe event handler either by name, namespace or handler reference  
  * `window.xcall(name:string [, arg0, ..., argN]): any`

    Interaction with native behaviors attached to the window. `Window.this.xcall("foo")` will end up in [`handle_scripting_call()`](https://github.com/c-smile/sciter-js-sdk/blob/main/include/sciter-x-behavior.h#L749) of native behavior attached to the window using [SciterWindowAttachEventHandler](https://github.com/c-smile/sciter-js-sdk/blob/main/include/sciter-x-behavior.h#L898) API.


#### class methods and properties:

  * `Window.this` - instance of Window class - this window reference;
  * `Window.screenBox([monitor,] whatBox, boxPart)` - reports geometry of desktop, TBD
  * `Window.modal(JSX) : any` - shows message boxes: `<info>..</info>`, `<alert>..</alert>`, `<error>..</error>`, `<question>..</question>`.
  * `Window.modal{params} : any` - shows window as dialog, for params see `new Window {params}` above. The function returns window close value of `Window.this.close(valToReturn)` call in the window. 

#### events

Use `Window.this.on("eventname", handler)` to subscribe to these events: 

  * `"statechange"` - after `window.state` change 
  * `"resolutionchange"` - after window moved to another monitor with different resolution, or user have changed screen resolution. 
  * `"replacementstart"` 
  * `"replacementend"` - user start/end moving or resizing window chrome. 

