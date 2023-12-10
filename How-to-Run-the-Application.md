## To build and deploy locally

<details>
  <summary>1. Clone the repository or pull the latest</summary>

- If you have `git` locally installed, you can clone the repository by running `git clone `
For more options on how to clone a repository, reference [these instructions from GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

</details>

<details>
  <summary>2. Install required software</summary>

- This application is based on Node.js. To build and run the application, make sure you have this on your machine. It is recommended to have node version 18 or greater. Test by running:
```
node --version
```
Test that you have npm available by running:
```
npm --version
```
- If you do not have these on your machine, follow [these instructions](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) to install.

</details>

<details>
  <summary>3. Install application dependencies</summary>

- Change directories to be inside the git repository you cloned. For example, `cd sw-doc-training`.
- Run `npm install`

</details>

<details>
  <summary>4. Run the application</summary>

- Build and run the local application by running: `npm run docs:dev`
- Navigate to [http://localhost:8080](https://localhost:8080)

</details>