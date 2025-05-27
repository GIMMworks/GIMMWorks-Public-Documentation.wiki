These are a set of guidelines for best practices while coding in our web apps. Please follow these unless they do not work to the specifications of the project.
### Labeling Standard
---
**Variables**  - camelCase
**Constants** -  FULL CAPS
**Functions** - PascalCase Verbs (Get, Set, Update, Delete, etc…)
**File Names**  - Uppercase
**Components** - lowercase

### Web Pages vs Components
---
When working on a website it's important to know the different between web pages and components and when to use them. Understanding that can ensure more reusability between webpages and faster development.

#### The Difference

##### Webpages: 
A high level react document that has a dedicated route through the url to it. Its purpose is to host content including: text, images, server side connections and anything else that is needed for the client side to render properly.

A simple way to think about it is this: If you can see if on the navbar or push a button to get to it, it's a webpage.
##### Components:
A component is a lower level react document that has one expressed purpose to complete. It has all of the needed functionality for that purpose contained within it with the intention of being used across multiple pages.

Buttons, navbars, tables, and others are good examples of components.

#### The Decision
A page should only be created when you are trying to create new content for the website, if you need a overarching page to handle that.

A component should be created when you know this functionality is going to be used across multiple pages and can be contained within one react document.

### Documentation Rules
---
Documentation is very important for ensuring readability of our websites and projects. At the end of the day follow these rules but if something seems complicated just comment out.
##### Page Header
- At the top of a page there should be a comment that has a simple description of what the page is for and what functionality it contains.

Example:

<img width="395" alt="Pasted image 20250214150923" src="https://github.com/user-attachments/assets/d70801a6-3f96-432e-873d-ace9a7913d64" />

##### Function Comments
- Each function that is created in a page should have a short description above it explaining what it does.
- If the function has a more complicated piece to it then it needs a // comment explaining what it's for

Example: 

<img width="601" alt="Pasted image 20250214151226" src="https://github.com/user-attachments/assets/b179325f-eaf2-458d-b470-7f2f6ce6cb91" />

##### CSS Comments
- For each page or types of CSS styles there should be a comment above the a section to more easily identify where you are in a page.

Example:

<img width="677" alt="Pasted image 20250214151545" src="https://github.com/user-attachments/assets/cdbb85aa-cd03-456c-889d-b74361fc7df6" />

### Style Rules
---
When creating CSS rules for our websites you should follow these guidelines to ensure css is easy to navigate and update.

##### Creating a CSS Style

1. Name should be simple and make sense for it's purpose
2. Style should only contain what is necessary to make it work

Example:

<img width="153" alt="Pasted image 20250214155432" src="https://github.com/user-attachments/assets/ca5cac2b-de60-433e-8dad-882740de0694" />

###### CSS Page List:
Each project should have these three CSS files and you need to create your styles accordingly.
There might be a need for more than one but try to keep them within these three to start.

- index.css - All basic styles should go in here, things that will be across all pages
- components.css - All unique styles for buttons, boxes and etc... should go in here
- bootstrap.css - All styles overriding bootstrap go here that way they are easy to find