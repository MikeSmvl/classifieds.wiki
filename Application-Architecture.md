# Architecture

Our application follows the client-server architectural style.

<img src="https://s3-us-west-1.amazonaws.com/morpheus-staging/system/spud_media/275/original/node2.jpg?1420487473" width="300" height="250">

The client sends HTTP requests to the Node JS server, which processes the requests and returns a response to the client.
More information about how Node JS handles requests can be found on its official site.

### State Management Pattern
Our application uses Vuex, a state management pattern, to maintain a centralized store for all the components in the application. It is based on the concept of one-way data flow.

The diagram below provides an overview of one-way data flow.

### One-way data flow

<img src="https://vuex.vuejs.org/en/images/flow.png" width="300" height="250">

### Application architecture
Besides managing the state of the application, VuEx also provides a stable structure for our code enhancements and maintainability.

The diagram below provides an architectural view of VuEx that has been applied to our application.

<img src="https://vuex.vuejs.org/en/images/vuex.png" width="300" height="250">

More details about VuEx can be referenced from the [VuEX](https://vuex.vuejs.org/en/intro.html) website.


### Block architecture

The block diagram below depicts the software architecture of our application. It shows the several components and connectors involved in all modules of the application.

<img src="https://github.com/MikeSmvl/classifieds/blob/master/classifieds_architecture_diagram.png" width="100%" height="100%">

Our application uses 4 modules of the Firebase Cloud.
1. Firebase-app: core components to initialize firebase.
2. Firebase-auth: authentication feature linked to firebase.
3. Firebase-database: data model of the application.
4. Firebase-storage: used to store blob model.

The main modules of our application are:
1. Vue - modules for the layout templates.
2. Vuetify - modules representing the material components.
3. Router - modules for controlling the routing of pages.
4. VuEx container - controlling the actions, mutations, state and getters modules.

### Reference material
Our application is build using the module bundler webpack (see [Webpack](https://webpack.js.org/concepts/) for more details)

The dependencies for the module is listed from the "package.json" file.

The diagram has been drawn using the "[Draw.io](https://www.draw.io/)" online editor and data file "[Classified Architecture Data File](https://github.com/MikeSmvl/classifieds/blob/master/classifieds_architecture_diagram.xml)" is located at the root of the master branch.

