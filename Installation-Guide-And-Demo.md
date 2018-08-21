## Demo Link

There's always https://hackru.org, but that may or may not be up.  
You can also try checking http://hackru-frontend.s3-website-us-west-2.amazonaws.com/dashboard.html, which is a test deploy.

## Installing our version

1.  After cloning in and [setting up a feature branch](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow), get `nvm` in your computer.  Use something like `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash`.  Don't forget to source your `.bashrc` afterwards.
2.  `nvm install 10` to get a new release of Node.  Double check with `node -v`.  Then install all the dependencies listed in `package.json` using `npm install`.
3.  You should have a `.env` in the project root and a `config_resume.js` in `src/resources`. These are purposely listed in the `.gitignore`, and you'll have to acquire them separately.
4.  Check things out by starting the server: `npm start`.  If our instance of LCS is up, you will be able to create a new user and play around.  

## Deploying

Incidentally, there already is a [guide](https://github.com/HackRU/lcs/wiki/HTTPS) on deploying.  Please check it out.  There are existing deploy scripts for AWS S3 - but these aren't going to be worth anything without the proper credentials, which you will likely have to provide.  