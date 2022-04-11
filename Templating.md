<h2>Introduction</h2>
<p>Template engines are used when you want to rapidly build web applications that are split into different components. Templates also enable fast rendering of the server-side data that needs to be passed to the application.

For example, you might want to have components such as body, navigation, footer, dashboard, etc.</p>

<h2>Templating engines</h2>
<p align="center">
    <img src="images/pug.png" width="300">
    <img src="images/handlebars.png" width="300">
    <img src="images/ejs.jpeg" width="300">
</p>
<p>For building the application I researched 3 popular templating engine pug, express-handlebars, ejs</p>
<h2>Syntax</h2>
<p>I decided to compare the syntax and choose which one is my favorite</p>

<h3>Ejs</h3>

```
    <% if (user) { %>
        <h2><%= user.name %></h2>
    <% } %>
```

<p>The syntax looks kinda unclear to me but it was a top contender</p>

<h3>Express-handlebars</h3>

```
    {{#each users}}
        <div class="user">
            <div class="user-img"></div>
            <span>{{firstname}}</span>
        </div>
    {{/each}}
```

<p>Clear syntax and works well with express</p>

<h3>Pug</h3>

```
    doctype html
html(lang="en")
  head
    title= pageTitle
    script(type='text/javascript').
      if (foo) bar(1 + 5);
  body
    h1 Pug - node template engine
    #container.col
      if youAreUsingPug
        p You are amazing
      else
        p Get on it!
      p.
        Pug is a terse and simple templating language with a
        strong focus on performance and powerful features.
```

<h2>Decision</h2>
<p><strong>Express-handlebars</strong> ended up being the one I used for building the application. The reason for this is because</p>
<ul>
    <li>Logic-less templates do a great job of forcing you to separate presentation from logic.</li>
    <li>Clean syntax leads to templates that are easy to build, read, and maintain.</li>
    <li>Compiled rather than interpreted templates.</li>
</ul>