You want to show a list of your objects on a normal page? This shows one possible workflow with objects. 

Including 4 key components:
* Button to add an object
* Button to save an object
* Button to delete an object
* List rendering the all objects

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

```javascript
import find from 'lodash/fp/find'
import { update } from 'penguin.js'

export function mount (ctx, props, el) {
  el.addEventListener("click", e => {
    e.preventDefault()
    saveGloabl(ctx, props, el)
    ctx.save()
  })
}

function saveGloabl ( ctx, props, el ) {

  const id = window.location.pathname.split( '/' )[ 3 ]

  const { store } = ctx
  const { fields } = store.getState()
  // same as: const fields = ctx.store.getState().fields

  const teamMembers = fields.teamMembers || []

  const image = fields.image
  const name = fields.name
  const content = fields.content
  const url = fields.url

  const teamMember = find( { id }, teamMembers )
  const newTeamMembers = (
    teamMember == null
      ? [ ...teamMembers, { id, image, name, content, url } ]
      : (
        teamMembers.map(
          m => (
            m.id === id
              ? { id, image, name, content, url }
              : m
          )
        )
      )
  )

  store.dispatch( update( { teamMembers: newTeamMembers } ) )
}

export function render ( ctx, props ) { return { replace: '' } }
```

1. We use lodash (don't forget to `npm i -S lodash`).
2. In addition to the default save button, here we also call `saveGloabl()`.
3. We get the fields from the store.
4. `teamMembers` is a global field. If it does not exist yet, we initialize it with an empty array.
5. `image`, `name`, `content` and `url` are our object fields (from the current object). The one every team member has.
6. We check if the id exists in the `teamMember` field. If it does not exists yet, we add it to the array, otherwise we update the element. The updated array is `newTeamMembers`.
7. We dispatch an update function on the store. `fields.teamMembers` is overwritten with the updated array `newTeamMembers`.
8. `ctx.save()` will now save the current data twice. Once in the object and once in the global field `teamMembers`.
9. In the render function we delete the button. So it won't exist in our production code and the mount code will not be included.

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

## List rendering the all objects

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