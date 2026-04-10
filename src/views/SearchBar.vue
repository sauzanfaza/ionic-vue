<script setup lang="ts">
import { IonButton } from '@ionic/vue';

const emit = defineEmits<{
    (e: 'search', value: string): void
}>()

function onInput(e: Event) {
    const target = e.target as HTMLInputElement
    emit('search', target.value)
}

</script>

<template>
    <div class="flex gap-2">
          <input 
          type="text" 
          class="border p-4 rounded-2xl"
          placeholder="search mahasiswa"
          @input="onInput">
            <ion-button color="success">Search</ion-button>
        </div>
</template>
<style scoped>

</style>