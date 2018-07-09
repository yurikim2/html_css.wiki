

# Starting with HTML
> Let's try making our simplest code using HTML!
## Our First HTML Code
1. Open NotePad application  
_These instructions are made assuming the user is using Windows OS_
2. Type in the following code  
`<h1>This is my first page.</h1>`
3. Save the file as `index.html`  
_Make sure you set the file format to 'All files'_
4. Find the file from File Explorer and drag the file to a new tab in Chrome browser
![simple-drag](img/simple-drag.png)
5. You have just made your first code with HTML!  
The \<h1\> is a heading 1 tag, which is used to define the most important heading.  
## Let's try adding some more code!
Try adding some code to your `index.html` file like below.  
```html
<!-- start of page -->
<h1>This is my first page.</h1>
<!-- explanation about my feelings -->
<p>I am very proud of it. 
  Hurray! <br />
  Would you like to take a look at it?</p>
```
Then, drag it to your browser again to view how your page has changed.  
Your page should look similar as below.
![simple-code](img/simple-code2.png)
What kind of changes do you notice? Let's go over them.  
* **You cannot see the content between `<!--` and `-->` on the browser!**  
    This is because `<!--` and `-->` are used to indicate the start and the end of a comment.  
    > A **comment** is a piece of code which is ignored by the browser. It is used to clarify codes. Using comments is a good practice to enhance code readability as your code gets more complicated.
* **The content displayed by the `<p>` tag is smaller**  
    The `<p>` tag is used to indicate paragraphs
* **Pressing Enter on your code does not mean a new line on the browser!**  
    HTML ignores new line made by pressing the \<Enter\> key.  
    _(It also does not reflect 2 or more spaces between letters)_
* **Instead, the `<br>` tag makes a line break**  
* **The `<br>` tag does not have an end tag!**  
    Elements with only a start tag and no content or end tag are called **empty element""s.  
    Empty elements can be closed in the opening tag like this: `<br />`. (This means exactly the same thing as `<br>`)

## Nested Structure of HTML





## HTML Document Structure
The following is the basic HTML document structure.
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Yuri's Page!</title>
  </head>
  <body>
    <h1>This is my first page.</h1>
    <p>I am very proud of it.</p>
  </body>
</html>
```


# Using C9 and GitHub Pages
> Let's start coding with C9 and build our own website using GitHub pages!
## Github Pages
Using GitHub Pages, we can host public web pages on GitHub's servers via Git repositories.  
_This is a very easy (and **free**) way to host static web pages!_

### Let's get started!
1. Go to [GitHub](https://github.com)
2. Create a GitHub account (keep the free plan)
3. Create a New User Pages Repository  
  _The Repository name should be **\<username\>.github.io**_    
  ![creating a repository](img/github-account.png)
4. Go to [C9](https://c9.io) and click the GitHub icon
5. Authorization
6. Enter your GitHub account email and password and sign in
7. Go to 'Repositories' and Clone your repo    
  ![c9-clone repo](img/c9-clone_repo.png)
8. Create a Workspace from repo    
  ![c9-create workspace](img/c9-create_workspace.png)
9. Upload your `index.html` file!    
  ![c9-upload file](img/c9-upload_file.png)
10. Some useful shortcuts for editing
    * Ctrl + s = save current file
    * Ctrl + z = undo previous action
    * Ctrl + Shift + z = redo the action
    * [and more](https://docs.c9.io/docs/keybindings)
11. You can use 'Preview' to check your changes in real time    
  ![c9-preview.png](img/c9-preview.png)
12. You can preview on your browser as well
  ![c9-preview on browser](img/c9-preview_browser.png)    
> You will have to reference the following 13~16 steps every time you want to reflect your changes to your GitHub repo.
13. Type `git status` on your bash to check untracked files  
  _Do not worry if you don't understand some ideas related to git! For now, let's just follow these instructions to host the pages we have made._
  ![c9-bash git status](img/c9-bash-status.png)
14. Type `git add index.html` on your bash to add your file  
  _Alternatively, you can type `git add .` to add all files that have changed! (which is, in our case, only the `index.html` file)_
15. Type `git commit -m "initial commit"` to commit your changes
16. Type `git push origin master` to push your commit to GitHub  
17. Go to your repo on GitHub and view your changes
18. On a new tab on your browser, go to your page by typing in the url `<username>.github.io`  
_You might need to wait 5-10 minutes_
  ![github-page hosted](img/github-page_hosted.png)