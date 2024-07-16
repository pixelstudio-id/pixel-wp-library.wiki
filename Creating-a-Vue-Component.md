1. Add this `dependencies`:

```
"vue": "^3.4.19"
```

2. And these `dev-dependencies`:

```
"@vue/compiler-sfc": "^3.4.15",
"eslint-plugin-vue": "^9.27.0",
"vue-loader": "^17.0.0",
"vue-style-loader": "^4.1.2",
"vue-svg-loader": "^0.16.0",
```

3. Uncomment all the Vue lines in `webpack.config.js`.

4. Now you can create `.vue` file like this:

```vue
<!-- TestComponent.vue -->
<script setup>
import { ref, computed } from 'vue';

defineProps({
  dataTitle: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <h2>{{ dataTitle }}</h2>
</template>

<style lang="sass" scoped>
</style>
```

5. Import and initiate the component in JavaScript file:

```js
import { createApp } from 'vue/dist/vue.esm-bundler';
import TestComponent from './TestComponent.vue';

function onReady() {
  const app = createApp({});
  app.component('test-component', TestComponent );
  app.mount('#app-wrapper');
}

document.addEventListener('DOMContentLoaded', onReady);
```

6. The script above targets a wrapper with the ID "app-wrapper". And it will replace `<test-component>` inside it with the rendered component. Usually we use shortcode so user can easily embed it anywhere.

```php
add_shortcode('test', 'my_shortcode_test');

function my_shortcode_test() {
  $title = 'Hello World';
  ?>
  <div id="app-wrapper" class="alignwide" v-cloak>
    <test-component
      data-title="<?= $title ?>"
    ></test-component>
  </div>
  <?php
}
```

7. Finally, use `[test]` shortcode to render it.