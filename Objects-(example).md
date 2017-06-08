You want to show a list of your objects on a normal page? This shows one possible workflow with objects. 

Including 4 key components:
* Button to add an object
* Button to save an object
* Button to delete an object
* List rendering all objects

For this example we assume, the object is called `team`.

## Preconfig

Before we start: We will save the objects not only as objects but will also create a global field that contains an array with the objects. This means, we save the data redundant.

So first make sure the field `teamMembers` is global. Edit this in the `package.json`:
```json
{
  ...
  "penguin": {
    ...
    "globals": [
      "teamMembers"
    ]
  }
}
```

## Button to add an object

```
// components/team_add_button.js
import slugify from 'slugify'

export function mount ( ctx, props, el ) {
  function relocate ( slug ) {
    window.location.href = `/${ctx.language}/team/${slug}`
  }

  el.addEventListener( 'click', () => {
    const id = prompt( "Name of the team member?" )
    relocate( slugify( id ) )
  })
}

export function render () { return { replace: '' } }
```

1. We use slugify (don't forget to `npm i -S slugify`).
2. We ask for a name. We create a slug out of the name. We relocate to a website using the current language, "team" and the slug.
3. Remember, if you access an object website and the object does not exist, it will be created.
4. It might be a good idea to check, weather the object does already exist. Here we don't do that.
5. In the render function we delete the button. So it won't exist in our production code and the mount code will not be included.

## Button to save an object

On the object page, we change the normal save button with this save button.

You can use [this component](https://www.npmjs.com/package/penguin-object-save) or build one yourself.

The component needs a `field` and a `keys` property.

Field: The field that contains an array with all the objects. Don't forget to add this fieldname to the package.json as a global field.

Keys: Takes an array with the names of the object fields (from the current object). E.g. `["image", "name", "content", "url"]`... asuming each object has an image, name, content and url.

## Button to delete an object

On the object page we show a delete button.

```javascript
import { update } from 'penguin.js'

export function mount( ctx, props, el ) {
  el.addEventListener( "click", e => {
    e.preventDefault()

    const id = window.location.pathname.split('/')[3]

    const { store } = ctx
    const { fields } = store.getState()

    const newTeamMembers = (
      fields.teamMembers.filter( m => m.id !== id )
    )
    
    store.dispatch(update({ teamMembers: newTeamMembers }))

    ctx.save( () => {
      ctx.destroy( () => {
        window.location.href = `/${ctx.language}/team`
      })
    })
  })
}

export function render( ctx, props ) { return { replace: '' } }
```

1. We filter the `teamMembers` array for the current id and create a new array `newTeamMembers` without the matching element.
2. In addition to the default save button, here we use a callback `ctx.destroy()`.
3. We redirect to the team page.

## List rendering all objects

Now we can write a component that renders a list with all existing team members.
For this case it comes in handy, that we can write components in other languages than JS. Here we use pug.
To activate pug, use the penguin-pug-transform. [For more info, check here.](https://github.com/domachine/penguin/wiki/Transforms)

In this case, we would mount this component on an `ul` element.

```pug
unless (fields.teamMembers == null)
  each m in fields.teamMembers
    //- available variables: id, image, name, content
    - var production = (process.env.PENGUIN_ENV === 'production')
    
    li
      .team-member
        span.tm-img(style=`background-image: url(${m.image}); background-size: cover;`)
        strong !{m.name}
      .member-info
        p !{m.content}
        unless (m.url === '' || m.url == null)
          a.btn.btn-alt.btn-medium(href=m.url) Read more
        unless production
          a.btn.btn-alt.btn-medium(href=`/${language}/team/${m.id}`) Edit

```