# DativeJs v2-alpha will be released soon.

The new features now are more incredible

- `render()` is not compulsory again

- `update: function ({data}){}` the update options has been depreciated

- `store` the store options has been depreciated too.In DativeJs v2-alpha after installing Dytejs, Dyte will be global. So you'll have to access it with the `$store`

- `Dative.use` has been depreciated use
```js
 var app = new Dative({
   el: "#app",
   ...,
   use: [function({ proto, instance, Dative }){
    // proto is the Dative.prototype
   // instance is the `this`
  // Dative is the Dative constructor
 }]
 })
```

- `template` The template for the instance can be written like this now

```html
<script type="text/dative" id="template">
  <div>
     <h1>I'm {{name}}. The creator of DativeJs</h1>
  </div>
</script>
```

```js {6}
 new Dative({
   el: "#app",
   data:{
     name: "Tobithedev"
   },
   template: "#template"
 })
```
- ``{{value}}`` We have reworked the mustache syntax.
***Before***
```ts
 template: `
   <!-- This will render -->
   <h1>{{ value }}</h1>
   <!-- This will not -->
   <h1>{{value}}</h1>
 `
```
The **V2** of DativeJs compiler need the mustache to have space

But in **v2-alpha**

```handlebars
<script type="text/dative" id="template">
   <!-- This will render -->
   <h1>{{ value }}</h1>
   <!-- This will render also -->
   <h1>{{value}}</h1>
</script>
```
- ``comment`` There are two ways to write a comment in DativeJs v2-alpha
First the html comment

```html
<!-- This is html comment -->
 <h1>{{ value }}</h1>
```

Second is like the ``reactjs`` comment 

```handlebars 
 {{/** This is a dative comment **/}}
<h1>{{value}}</h1>
```
The first comment will be rendered to the browser

The second will not be rendered

- ``iteration of array/object``
 Before in ``v2-v1``
```ts
 template: `
  <ul>
   ${
   this.data.foods.map(food=>{
     return `
      <li>${food}</li>
     `
   }).join("")
   }
  </li>
 `
```
 Now ``v2-alpha`` 

```handlebars
  <ul>
  {{#each (food as foods)}}
    <li>{{food}}</li>
  {{/each}}
  </ul>
```

- ``conditional rendering``
Before
```ts
  template: `
    <div dv-if="show">
      Yooo
    </div>
  `
```
And the dv-if doesn't work well and no else
So in ``v2-alpha`` we do

```handlebars
  {{#if (show)}}
    <h1>Yooo</h1>
  {{:elseif (typeof show == 'object')}}
   <p style="color: red">Error</p>
  {{:else}}
    <h1>Heyy</h1>
  {{/if}}
```