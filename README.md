# Electron Template
Basic Electron starter template using Vite, React, Taiwind CSS, TyoeScript (for UI), and ShadCN UI. End to end testing with Playwright.

---

# Getting Started
To get started, clone the repository and ensure Node.js and NPM are installed.
Navigate to the root of the directory and install dependencies with:
```sh
npm install
```

## Front End (UI) Development
To develop the UI only, you can run:
```sh
npm run dev:react
```

The dev server will be running on: [localhost:5123](http://localhost:5123/).

You can take advantage of hot module reloading (HMR), make changes and the ui will update in real time.

## Electron Desktop Development
To develop the Electron app as well as the front end, you can run:
```
npm run dev
```

It will spin up the dev server and automatically open the application window.

You can take advantage of hot module reloading (HMR), make changes and the ui will update in real time.

## Building Application for Distribution
To build a desktop executable (a portable .exe and an MSI installer), make sure to open a command prompt in Administrator mode. Then, cd to the directory of the repository, and you can run:

### For Windows
```sh
npm run dist:win
```

### For Linux
```sh
npm run dist:linux
```

### For Mac
```sh
npm run dist:mac
```

