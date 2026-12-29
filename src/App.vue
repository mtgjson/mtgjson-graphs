<template lang='pug'>
  main#app
    Page
</template>

<script>
import Page from './components/Page.vue';

export default {
  name: 'app',
  components: { Page },
};
</script>

<style lang="scss">
@use './assets/styles/main';
</style>

