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
<script setup>
import { ref, computed } from 'vue';

defineProps({
  title: {
    type: String,
    default: 'Hello World',
  },
});
</script>

<template>
  <h2>{{ title }}</h2>
</template>

<style lang="sass" scoped>
</style>
```