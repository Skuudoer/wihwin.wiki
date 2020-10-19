The application is built using app shell architecture that reliably and instantly loads on users' screens, similar to what you see in native applications.

The app "shell" is the minimal HTML, CSS and JavaScript required to power the user interface and when cached offline can ensure instant, reliably good performance to users on repeat visits. This means the application shell is not loaded from the network every time the user visits. Only the necessary content is needed from the network or local storage.

This approach relies on aggressively caching the shell (using a service worker) to get the application running. Next, the dynamic content loads for each page using JavaScript. An app shell is useful for getting some initial HTML to the screen fast without a network.

The benefits of an app shell architecture with a service worker include:

- Reliable performance that is consistently fast. Repeat visits are extremely quick. Static assets and the UI (e.g. HTML, JavaScript, images and CSS) are cached on the first visit so that they load instantly on repeat visits. Content may be cached on the first visit, but is typically loaded when it is needed.
- Native-like interactions. By adopting the app shell model, we create a cross-platform application with instant, native-application-like navigation and interactions, complete with offline support.
- Economical use of data. Design for minimal data usage and be judicious in what is cached.