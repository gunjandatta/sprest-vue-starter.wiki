### [[Previous Step|Step 2]]

# Solution Configuration

### Package Configuration (package.json)

#### 1) Update the Project Name

```js
{
  // Referenced by webpack.config.js as the output filename.
  "name": "project",

  // Referenced by webpack.config.js as the entry point of the solution.
  "main": "src/index.ts"
}
```

#### 2) Update Dev Environment (./index.html & ./assets/index.html)

The script file name reference will need to be updated to match the project name.

**./index.html**
```html
<html>

<head>
    <title>Development Environment</title>
</head>

<body>
    <div id="app"></div>
    <script src="dist/sprest-vue-starter.js"></script>
</body>

</html>
```

**./assets/index.html**
```html
<!-- The element to render the solution to -->
<div id="app"></div>

<!-- Reference the solution script -->
<script src="./project.js"></script>
```

#### 3) Add Libraries

Install the required libraries by running the `npm i` command. You can reference [npm](https://www.npmjs.com/) to search for the other libraries.

### [[Next Step|Step 4]]