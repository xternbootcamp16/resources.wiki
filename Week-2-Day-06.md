# Day 6: More Ajax
**Tuesday, June 7, 2016**

## Topics

### Ajax
* Check out [Ajax with jQuery: A Beginner's Guide](http://www.elated.com/articles/ajax-with-jquery-a-beginners-guide/);
* [GET vs. POST](http://www.w3schools.com/tags/ref_httpmethods.asp)

### CDNs
* [CDNjs](https://cdnjs.com/)
* [jQuery 2.2.4 on CDNjs](https://cdnjs.com/libraries/jquery/2.2.4)

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
```

## Presentations
* [Ajax - GET requests in detail, GitHub pages review](https://www.dropbox.com/s/r09un1jublt97hb/06%20Ajax%20-%20GET%20requests%20in%20detail.key?dl=0)

## Projects
* jMutants: [morning](https://github.com/xternbootcamp16/jmutants-afternoon) (with working _edit_ feature) | [afternoon](https://github.com/xternbootcamp16/jmutants-afternoon) (without edit, but with _mutant name_, _real_name_, and _power_)

## Links
* [Astronomy Picture of the Day](https://api.nasa.gov/api.html#apod)

```js
$.get({
  url: 'https://api.nasa.gov/planetary/apod',
  data: {
    API_KEY: 'DEMO_KEY',
    date: '2016-06-07'
  }
  success: function(data) {
    $(document.body).prepend('<img src="' + data.hdurl + '">');
  }
});
```

> If you plan to do much with the NASA APIs, you'll need to sign up for your own API_KEY, which is free.

## Homework

Try to get further with yesterday's homework.

Talk to the [Mutant School API]((http://getfretless.github.io/mutant-school-docs/?javascript#get-a-specific-mutant))!

### Baseline Goal
* Start a new project (or fork JSON People and work from there) that loads all Mutants from the API.
* When a new record is added to your app, create a new Mutant record by POSTing to the API.

### Bonus Credit
Add a button to delete individual mutants from the API.

### Mega Bonus Credit
Update existing mutant records.

### Super Mega Bonus Credit
Integrate the Mutant API with MegaRoster.

### Super Mega Bonus Credit Hyper Fighting
Add [Pok&eacute;mon](https://pokeapi.co/docsv2/#pokemon), [Star Wars characters](https://swapi.co/documentation), [Marvel heroes](http://developer.marvel.com/), or something else with an existing API.

> The Marvel API requires you to sign up for an API key.
