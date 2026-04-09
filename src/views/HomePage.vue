<template>
  <ion-page>
    <ion-content class="ion-padding">
      <ion-input v-model="name" placeholder="Nama" />

      <ion-button @click="submit">
        submit
      </ion-button>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
  import { ref } from 'vue';
  import { 
  IonPage, 
  IonContent, 
  IonInput, 
  IonButton 
} from '@ionic/vue'

  const name = ref<string>('')

  function submit() {
    console.log(name.value)
  }
</script>

<style scoped>

</style>