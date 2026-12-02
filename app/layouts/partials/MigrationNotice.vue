<template>
  <div class="w-full text-left">
    <div
      class="bg-red-100 rounded w-full py-2 px-4 text-red-700 mt-4 font-semibold">
      <div class="flex items-center justify-between">
        <span>
          <i class="eva eva-alert-triangle-outline mr-2" />
          <span class="mobile:hidden">
            ZIL moves to Ethereum. The Zilliqa chain freezes on 18 Dec 2026.
          </span>
          <span class="hidden mobile:inline">
            ZIL migration: 18 Dec
          </span>
        </span>
        <a
          href="#"
          class="text-red-700 underline ml-4 whitespace-no-wrap"
          @click.prevent="expanded = !expanded">
          {{ expanded ? 'Hide' : 'Details' }}
          <i
            :class="expanded ? 'eva-arrow-ios-upward-outline' : 'eva-arrow-ios-downward-outline'"
            class="eva" />
        </a>
      </div>
      <div
        v-if="expanded"
        class="pt-2">
        <migration-details />
      </div>
    </div>
    <z-modal
      :visible="showModal"
      :autoclose="false"
      custom-class="p-6">
      <div
        class="text-left"
        style="max-width:32rem">
        <h3 class="font-semibold text-xl mb-4 text-red-700">
          <i class="eva eva-alert-triangle-outline mr-1" />
          Zilliqa is moving ZIL to Ethereum
        </h3>
        <div class="bg-red-100 rounded p-4 text-red-700 font-semibold">
          <migration-details />
        </div>
        <z-button
          rounded
          class="migration-ack w-full mt-6 mb-0"
          @click="acknowledge">
          I understand
        </z-button>
      </div>
    </z-modal>
  </div>
</template>
<script>
import MigrationDetails from './MigrationDetails';

export default {
  name: 'MigrationNotice',
  components: {
    MigrationDetails
  },
  data() {
    return {
      expanded: false,
      showModal: false
    };
  },
  beforeMount() {
    if (localStorage.getItem('eth_migration_notice_seen') !== 'true') {
      this.showModal = true;
    }
  },
  methods: {
    acknowledge() {
      localStorage.setItem('eth_migration_notice_seen', 'true');
      this.showModal = false;
    }
  }
};
</script>
<style lang="scss" scoped>
.migration-ack.button {
  @apply bg-red-600;

  &:hover {
    @apply bg-red-700;
  }
}
</style>
