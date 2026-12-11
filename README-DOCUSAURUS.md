# Instructions
This is a brief summary of how to use this repository when updating the product manual.


## Installation
Installation of the software and dependencies is relatively straightforward.

1. Install Node.js
	This software can be downloaded here: https://nodejs.org/en/download
1. Install all the Node packages from `package-lock.json`
    ```sh
    npm install
    ```


> [!Note]
> `package-lock.json` provides a reproducible installation based on the lockfile, while `package.json` declares the project's dependencies. This repository uses the default Docusaurus configuration plus the [`Iconify`](https://docusaurus.community/knowledge/design/icons/iconify/) and [`docusaurus-plugin-image-zoom`](https://github.com/gabrielcsapo/docusaurus-plugin-image-zoom) React components.
> 
> ```
> npm install --save @iconify/react docusaurus-plugin-image-zoom
> ```



## Serve Locally
To build and serve the documentation locally on your computer, run the `npm run start` command. This allows users to preview their changes before committing them. Additional [option flags](https://docusaurus.io/docs/cli#options) can be used to control the IP address and port or whether a browser tab opens.


> [!TIP]
> Don't forget to install the node packages first. They are required to build and serve the documentation locally on your computer.
>
> ```
> npm install
> npm run start
> ```
>
> To serve the website locally, without opening a new tab:
>
> ```
> npm run start -- --no-open
> ```



## Deploy Website
A GitHub Action updates, builds, and deploys the documentation website to GitHub Pages. However, changes are not automatically reflected in the Algolia search index. Users must manually trigger the page crawler from their Algolia account.


> [!NOTE]
> The page crawler for the Algolia search index is preconfigured for this repository, but it runs only once a week.
