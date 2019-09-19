The Healthy Horizons project is structured as follows, for the most part.
```
.
├── package.json
├── server.js
├── ...
├── README.md
└── src/
    ├── 404.html
    ├── ...
    ├── login.html
    ├── style/
    ├── script/
    └── resources/
```

Any server related files (those written in Node.js) are stored in the root directory.  The script that starts the server is `server.js`.  Also in here is `package.json`, a file created by npm to track software packages for the project.  You can also find the README here.  This is the file you see when your first open the repository on GitHub.

Everything inside the `src` directory are files that will get sent to the client to view in a web browser.  In the root of the `src` directory are all the HTML files such as `home.html` and `login.html`.  There are three additional folders: `style` stores CSS files, `script` stores JavaScript files, and `resources` stores images and any other files.