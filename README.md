# React Debug Demo

This project is a sample React application designed for debugging practice using React Developer Tools. It contains intentional bugs that have been identified and fixed to demonstrate the debugging process.

## Features

- **User Profile Component**: Edit user information with local state management
- **Counter Component**: Increment/decrement counter with history tracking
- **Todo List**: Add and toggle todo items with progress tracking
- **Multiple State Management**: Demonstrates state flow between components

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- React Developer Tools browser extension (recommended)

### Installation
```bash
git clone <repository-url>
cd react-debug-demo
npm install
```

### Running the Application
```bash
npm start
```
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## Debugging Guide

### 1. Install React Developer Tools
- **Chrome**: [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- **Firefox**: [React Developer Tools](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)
- **Edge**: Available in Microsoft Edge Add-ons

### 2. Open Developer Tools
1. Press F12 to open browser developer tools
2. Look for the "⚛️ Components" and "⚛️ Profiler" tabs
3. If not visible, try refreshing the page

### 3. Debugging Features
- **Component Tree**: Inspect React component hierarchy
- **Props & State**: Monitor component props and state in real-time
- **Performance Profiler**: Analyze component render performance
- **Console Logging**: Track state changes and effect executions

## Bugs Fixed in This Demo

1. **useEffect Dependency Issues**: Fixed missing dependencies causing stale closures
2. **State Update Problems**: Resolved functional update issues in state setters
3. **Prop Passing Errors**: Corrected incorrect property references
4. **Performance Issues**: Eliminated unnecessary re-renders

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
