The Healthy Horizons project is structured as follows, for the most part.
```
.
├── package.json
├── server.js
├── ...
├── README.md
├── views/
|   ├── 404.ejs
|   ├── ...
|   └── index.ejs
└── src/
    ├── style/
    ├── script/
    └── resources/
```

Any server related files (those written in Node.js) are stored in the root directory.  The script that starts the server is `server.js`.  Also in here is `package.json`, a file created by npm to track software packages for the project.  You can also find the README here.  This is the file you see when your first open the repository on GitHub.

The `views` directory stores all EJS files.  These files are manipulated by the server before sent off to the client.  Any other files sent to the client are located in the `src` directory. In the `src` directory there are three folders: `style` stores CSS files, `script` stores JavaScript files, and `resources` stores images and any other files.