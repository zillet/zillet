<template>
  <div class="container">
    <Notifications />
    <MigrationNotice />
    <Navigation />
    <Nuxt />
    <Footer />
    <Onboarding />
  </div>
</template>
<script>
import Navigation from './partials/navigation';
import Footer from './partials/Footer';
import Onboarding from './partials/Onboarding';
import MigrationNotice from './partials/MigrationNotice';

export default {
  name: 'Default',
  components: {
    Navigation,
    Footer,
    Onboarding,
    MigrationNotice
  }
};
</script>
<style lang="scss" scoped>
.container {
  max-width: 960px;
  width: 100%;
  padding: 0rem 1rem;
}
</style>
