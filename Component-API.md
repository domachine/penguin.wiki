* `render(ctx, props)`
  * Called on the server
  * Should return a string or an object that must contain on or more of the following properties:
    * `replace` - A string as value that is used to replace the `outerHTML` of the html element
    * `attrs` - An object which gets merged into the attributes of the html element

* `mount(ctx, props, el)`
  * Called on the client
  * Should initialize `el`

* `ctx`
  Provides information and actions on the current page/object.
  * `save([callback])` - Saves the page/object
  * `publish([callback])` - Publishes the page/object
  * `destroy([callback])` - Destroy the object (only valid for objects)
  * `store` - The redux store
  * `language` - The current language

* `props`
  Contains all props passed by the developer of the website (through `data-props`)

* `el`
  The dom element the component is mounted on