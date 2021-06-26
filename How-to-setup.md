Note: Some of the steps below depending on whether you're using firebase from a CDN or npm or yarn.

# 1. Initialize **firebase** and set it to an instance property

Initialize firebase instance by your **Firebase Config Object**<sup>[1](#myfootnote1)</sup> at the very first of your ``main.js``. Then set it to the vue [Instance Property](https://vuejs.org/v2/cookbook/adding-instance-properties.html) **$firebase** as **Vue.prototype.$firebase**. For example:



### sample main.js
```vue{13}
// import firebase
import firebase from 'firebase'

const firebaseConfig = {
  apiKey: process.env.VUE_APP_apiKey,
  authDomain: process.env.VUE_APP_authDomain,
  databaseURL: process.env.VUE_APP_databaseURL,
  projectId: process.env.VUE_APP_projectId,
  storageBucket: process.env.VUE_APP_storageBucket,
  messagingSenderId: process.env.VUE_APP_messagingSenderId,
  appId: process.env.VUE_APP_appId,
};

// initialize firebase
firebase.initializeApp(firebaseConfig);
// set firebase to an instance property
Vue.prototype.$firebase = firebase

new Vue({
  router,
  vuetify,
  render: h => h(App)
}).$mount('#app')
```
You can pass the values to ``process.env`` by [.env file](https://cli.vuejs.org/guide/mode-and-env.html#environment-variables) on your local environment, or [Netlify Build environment variables](https://docs.netlify.com/configure-builds/environment-variables/?_ga=2.200091182.10426309.1617511562-26118361.1617511562) for example.

The $firebase, which has been initialized, is intended to be used by the components.

Note that initialization of the firebase app can be available only **one time**, second time initialization must be caused an error. So, initialized firebase app should be pathed to components like this manner.

Refer to a real implementation on a [sample project](https://github.com/UedaTakeyuki/vue-faui-user-fe-sample/blob/main/src/main.js#L33).

<a name="myfootnote1">1</a>: Refer [firebase document](https://firebase.google.com/docs/web/setup#add-sdks-initialize) for detail.


# 2. Add a computed to Vue global mixin.
## 2.1 import ``AccountRoutes``
At your main.js file on your Vuetify project, import the ``AccountRoutes`` component of this package. If you're using ``firebase`` as installed with ``npm`` or ``yarn``, import ``vue-faui-user-fe2/account`` as follow:

```
import {AccountRoutes as AccountRoutes} from 'vue-faui-user-fe2/account'
```

If you're using ``firebase`` CDN, import ``vue-faui-user-fe2/accountCDN`` as follow:

```
import {AccountRoutesCDN as AccountRoutes} from 'vue-faui-user-fe2/accountCDN'
```

## 2.2 set global mixin.
At your main.js file on your Vuetify project, call ``AccountRoutes.init()`` and set the return value to your Vue global mixin as ``computed`` option as follow:

```
Vue.mixin({
  computed: AccountRoutes.init()
})
```

## 2.3 Available instance properties

With this mixin, the following [instance properties of vue](https://jp.vuejs.org/v2/cookbook/adding-instance-properties.html) get available on your Vue project automatically. No need to call the firebase SDK yourself.

- ``$isLogin``: boolean, the initial value is ``false``, get be ``true`` when user logged in by firebase auth, get be ``false`` when user logged out.
- ``$isEmailVerified``: boolean, the initial value is ``false``, get be ``true`` when user logged in an account with the verified email address.
- ``$displayName``: string, the initial value is ``""``, get be the firebase auth display name when user logged in.
- ``$user_email``: string, the initial value is ``""``, get be the firebase auth user email address when user logged in.
- ``$user_id``: string, the initial value is ``""``, get be the firebase auth user id when user logged in.


V1.1 or later, there is 2 possible way to set up Login component as follows:

- [Use package internal Login component.](https://github.com/UedaTakeyuki/vue-faui-user-fe/wiki/How-to-setup-v1.1#21-use-package-internal-login-component)
- [Use copied Login component.](https://github.com/UedaTakeyuki/vue-faui-user-fe/wiki/How-to-setup-v1.1#21-use-copied-login-component)

The former is simple to use, the latter is simple of internal structure. So I recommend using the former one and try the latter one in case some trouble.

## 2.1 Use package internal Login component.
Just one additional required to last section, not only the firebase instance but also the **firebaseui** instance you should set to the vue [Instance Property](https://vuejs.org/v2/cookbook/adding-instance-properties.html) at your ``main.js``. Following is a sample:

### sample main.js
```vue{13}
// import firebase
import firebase from 'firebase'

// *** ADDITION *** import firebaseui
import * as firebaseui from 'firebaseui'

const firebaseConfig = {
  apiKey: process.env.VUE_APP_apiKey,
  authDomain: process.env.VUE_APP_authDomain,
  databaseURL: process.env.VUE_APP_databaseURL,
  projectId: process.env.VUE_APP_projectId,
  storageBucket: process.env.VUE_APP_storageBucket,
  messagingSenderId: process.env.VUE_APP_messagingSenderId,
  appId: process.env.VUE_APP_appId,
};

// initialize firebase
firebase.initializeApp(firebaseConfig);
// set firebase to an instance property
Vue.prototype.$firebase = firebase
// *** ADDITION *** set firebaseui to an instance property
Vue.prototype.$firebaseui = firebaseui

new Vue({
  router,
  vuetify,
  render: h => h(App)
}).$mount('#app')
```

## 2.2 Use copied Login component.

Due to [technically unresolved issues](https://github.com/UedaTakeyuki/vue-faui-user-fe/wiki/unresouved-technical-issue), we can't get success to include the following vue components which are required for login authentication into our package.

- Login.vue
- EmailVerificationRequest.vue

For now, copy them from the following repositories to your application from:

``https://github.com/UedaTakeyuki/vue-faui-user-fe/tree/main/src/components``

As for the destination to the copy, every place is available as long as under ``src`` folder of your application project, for example, under ``src/components``

I recommend using ``svn export`` like [this script](https://github.com/UedaTakeyuki/vue-faui-user-fe-sample/blob/main/src/components/updateLogin.sh) to copy without any miss. Copy [this script](https://github.com/UedaTakeyuki/vue-faui-user-fe-sample/blob/main/src/components/updateLogin.sh) to your ``src/components`` and execute this in a convenient way.

# 3. Set Login component on your ``App.vue`` file

Import ``{AccountRoutes}`` from 'vue-faui-user-fe' and call ``AccountRoutes.init()`` at created timing. Import Login and set ``<Login/>`` avobe the ``<v-content>``

In Case your Login component is package internal as mentioned in section 2.1, your Login component should be imported from ``vue-faui-user-fe`` as follow:

### sample APP.vue with package internal Login component
```vue
<template>
  <v-app>
    <Login/>
    <v-content>
      <router-view></router-view>
    </v-content>
  </v-app>
</template>

<script>
import {AccountRoutes, Login} from 'vue-faui-user-fe'
//import Login from '@/components/Login'
export default {
  name: 'App',
  components: {Login},
  created(){
    AccountRoutes.init()
  }
};
</script>
```
In Case your Login component is copied as mentioned in section 2.2, your Login component should be imported from your copied path (ex: /src/components) as follow:

### sample APP.vue with package internal Login component
```vue
<template>
  <v-app>
    <Login/>
    <v-content>
      <router-view></router-view>
    </v-content>
  </v-app>
</template>

<script>
import {AccountRoutes/*, Login*/} from 'vue-faui-user-fe'
import Login from '@/components/Login'
export default {
  name: 'App',
  components: {Login},
  created(){
    AccountRoutes.init()
  }
};
</script>
```

After ``AccountRoutes.init()`` will be called, the following variables get available in the component.

- $isLogin: boolean, the initial value is ``false``, get be ``true`` when user logged in by firebase auth, get be ``false`` when user logged out.
- $isEmailVerified: boolean, the initial value is ``false``, get be ``true`` when user logged in an account with the verified email address.
- $displayName: string, the initial value is ``""``, get be the firebase auth display name when user logged in.
- $user_email: string, the initial value is ``""``, get be the firebase auth user email address when user logged in.
- $user_id: string, the initial value is ``""``, get be the firebase auth user id when user logged in.

You can refer to these in your application through vue's [refs special attribute](https://vuejs.org/v2/api/#ref), for example, in case you **referred** Login component as **login** as following,

```vue
<Login ref="login"/>
```

You can refer ``$isLogin`` in your application <script> as follows:

```
this.$refs.login.$isLogin
```

Note, as mentioned in [refs special attribute](https://vuejs.org/v2/api/#ref), ```$refs is also non-reactive, therefore you should not attempt to use it in templates for data-binding.```

Refer to a real implementation on a [sample project](https://github.com/UedaTakeyuki/vue-faui-user-fe-sample/blob/main/src/App.vue).

# 4. On your ``router.js`` file, expand AccountRoutes.routes into your ``routes`` array.

Import AccountRoutes from ``vue-faui-user-fe`` and export AccountRoutes.routes into your ``routes`` array as following:

### sample router.js
```vue
import Vue from 'vue'
import Router from 'vue-router'
import Home from './views/Home.vue'

// import AccountRoutes
import { AccountRoutes} from "vue-faui-user-fe"

Vue.use(Router)

const router =  new Router({
  mode: 'history',
  base: process.env.BASE_URL,
  routes: [
    {
      path: '/',
      name: 'home',
      component: Home
    },

      // Expand into routes array
    ...AccountRoutes.routes,
  ]
})
```

By this step, the following routes related to account management get available.

- path: '/account', name: 'account', The view for front menu of account
<img src="https://github.com/UedaTakeyuki/vue-faui-user-fe/blob/main/img/ss.2021-04-03%2020.21.04.png" width="30%">

- path: '/changeemail',name: 'changeemail',
<img src="https://github.com/UedaTakeyuki/vue-faui-user-fe/blob/main/img/ss.2021-04-03%2020.21.14.png" width="30%">

- path: '/changename',name: 'changename',
<img src="https://github.com/UedaTakeyuki/vue-faui-user-fe/blob/main/img/ss.2021-04-03%2020.21.31.png" width="30%">

- path: '/newpassword',name: 'newpassword',
<img src="https://github.com/UedaTakeyuki/vue-faui-user-fe/blob/main/img/ss.2021-04-03%2020.21.43.png" width="30%">

- path: '/signout',name: 'signout',
<img src="https://github.com/UedaTakeyuki/vue-faui-user-fe/blob/main/img/ss.2021-04-03%2020.21.53.png" width="30%">

- path: '/deleteaccount',name: 'deleteaccount',
<img src="https://github.com/UedaTakeyuki/vue-faui-user-fe/blob/main/img/ss.2021-04-03%2020.22.06.png" width="30%">
Refer to a real implementation on a [sample project](https://github.com/UedaTakeyuki/vue-faui-user-fe-sample/blob/main/src/router.js).

# 5. In case you are using [vuetify-nav](https://www.npmjs.com/package/vuetify-nav) add **Account** menu into Navigation.
The account settings menu provided by **vue-faui-user-fe** can be merged into [vuetify-nav](https://www.npmjs.com/package/vuetify-nav) by just adding ``AccountRoutes.menuItem`` into **links** data on your ``App.vue`` file as follow:

### sample App.vue
```vue
<template>
  <v-app>
    <Navbar titleStr="Demo App" :links="links">
    </Navbar>
    <Login ref="login"/>
    <v-content>
      <router-view></router-view>
    </v-content>
  </v-app>
</template>

<script>
import {AccountRoutes, PurchaseRoutes, Login} from 'vue-faui-user-fe'
import {Navbar} from 'vuetify-nav'
//import Login from '@/components/Login'
export default {
  name: 'App',
  components: { Navbar, Login },
  data: () => ({
        links: [
      { icon: 'home', text: 'Home', route: '/'},
      AccountRoutes.menuItem,
    ]
  }),
  created(){
    AccountRoutes.init()
  }
};
</script>
```

Refer to a real implementation on a [sample project](https://github.com/UedaTakeyuki/vue-faui-user-fe-sample/blob/main/src/App.vue).
