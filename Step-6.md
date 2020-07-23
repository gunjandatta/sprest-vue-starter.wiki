### [[Previous Step|Step 5]]

# Demo

## Upload Solution Assets

![Upload Assets](images/upload-assets.png)

* index.html - Uploaded from the solution ```assets``` folder
* project.js - Uploaded from the solution ```dist``` folder
* demo.aspx - Created in the next step

## Add Solution To Page

The first step is to create a classic wiki or webpart page. Go to the "Pages" library and select "New" -> "Web Part Page" to create a classic webpart page.

1. Access the browser console window (F-12 or Ctrl+Shift+I)
2. Reference the solution

```var s=document.createElement("script"); s.src="/clientsideassets/solution/project.js"; document.head.appendChild(s);```

3. Add Solution to Page

The global variable name was defined in the ```src/strings.ts``` file.

```MyProject.Configuration.addToPage("/clientsideassets/solution/demo.aspx");```

![Add Solution](images/add-solution.png)

### Solution

![Solution](images/solution.png)

## Start Coding

That's it. You're now setup to start coding your SharePoint solution.