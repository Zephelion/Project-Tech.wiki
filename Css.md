<p align="center">
    <img src="images/sass.png" width="400">
</p>
<h2>Overview</h2>
<p>While building the application I used sass preprocessor. The reason for this is to ensure that writing css easy and cleanly divided is.</p>

<h3>What is sass?</h3>
<p>Sass (short for syntactically awesome style sheets) is a preprocessor scripting language that is interpreted or compiled into Cascading Style Sheets (CSS). SassScript is the scripting language itself.

Sass consists of two syntaxes. The original syntax, called "the indented syntax," uses a syntax similar to Haml.[2] It uses indentation to separate code blocks and newline characters to separate rules. The newer syntax, "SCSS" (Sassy CSS), uses block formatting like that of CSS. It uses braces to denote code blocks and semicolons to separate rules within a block. The indented syntax and SCSS files are traditionally given the extensions .sass and .scss, respectively.</p>

<h2>Usage</h2>
<p>I first installed sass through npm and then I made a sass folder that will contain all of my sass files.</p>
<img src="images/scss.png">

<p>Running the script below will compile all the written scss to css and it will all be compiled into app.css</p>

```
"scss": "node-sass --watch scss/app.scss -o public/css --output-style compressed",
```

<h2>Features</h2>
<p>sass makes use of nesting</p>

```
main.start{
    background-color: $main-color;
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: end;
    row-gap: 80px;
    overflow: hidden;

    div.welcome{

        h1.welcome-message{
            color: white;
            font-family: 'Segoe UI';
            font-weight: 100;
            text-align: center;
            width: 41%;
            margin: auto;
        }

        h2{
            color: white;
            font-family: 'Segoe UI';
            font-weight: 100;
            text-align: center;
        }
    }
```


