<p>Linters can help developers write better and more readable code. It is easier for a team to read code, if its written in one style. This includes rules on whitespace, punctuation and specifics of the language you write in. A linter will warn you when you deviate from the standard and help you correct your code. I looked up some linters that i can use in my project.</p>

<p align="center">
    <img src="images/eslint.jpeg" width="350">
    <img src="images/jslint.jpg" width="300">
</p>

<ul>
    <li>ESLint</li>
    <li>JSLint</li>
</ul>

<h2>ESLint vs JSLint</h2>
<p><strong>ESLint:</strong> The fully pluggable JavaScript code quality tool. A pluggable and configurable linter tool for identifying and reporting on patterns in JavaScript. Maintain your code quality with ease;</p>
<p><strong>JSLint:</strong> A Code Quality Tool for Javascript. It is a static code analysis tool used in software development for checking if JavaScript source code complies with coding rules. It is provided primarily as a browser-based web application accessible through their domain, but there are also command-line adaptations. The problem with JSLint is that you cant configure it to your liking. It enforce specific rules on the user where as ESLint gives you the freedom to configure it how you want.</p>

<h3>Winner</h3>
<p>I choose to work with ESLint because of recommendations from peers and the flexibility it gives you. JSLint lacks the customization that ESLint offers to you.</p>
<h2>Configuration</h2>

```
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es2021": true,
        "node": true
    },
    "extends": [
        "eslint:recommended",
        "prettier"
    ],
    "parserOptions": {
        "ecmaVersion": "latest"
    },
    "rules": {
        "semi": ["error", "always"],
        "quotes": ["off", "double"],
        "indent": ["error", "tab"]
    }
}

```