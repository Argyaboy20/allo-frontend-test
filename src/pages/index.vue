<script lang="ts" setup>
import { computed, onMounted } from 'vue'
import { useRocketStore } from '@/stores/rocket'

const store = useRocketStore()

// idle dianggap loading, biar tidak ada kedipan kosong sebelum onMounted
const isLoading = computed(() => store.status === 'idle' || store.status === 'loading')

onMounted(() => store.loadRockets())
</script>

<template>
  <v-container>
    <h1 class="text-h5 text-sm-h4 mb-4">SpaceX Rockets</h1>

    <v-row v-if="isLoading">
      <v-col v-for="n in 6" :key="n" cols="12" sm="6" md="4" lg="3">
        <v-skeleton-loader type="image, article" />
      </v-col>
    </v-row>

    <ErrorState
      v-else-if="store.status === 'error'"
      title="Could not load rockets"
      :message="store.error"
      @retry="store.loadRockets(true)"
    />

    <v-row v-else>
      <v-col v-for="rocket in store.filtered" :key="rocket.id" cols="12" sm="6" md="4" lg="3">
        <RocketCard :rocket="rocket" />
      </v-col>
    </v-row>
  </v-container>
</template>