<script setup lang="ts">
  import { computed, ref } from 'vue';
  import { 
  IonPage, 
  IonContent, 
  IonTitle,
  IonButton,
} from '@ionic/vue'
import SearchBar from './SearchBar.vue';


const seacrh = ref('')
  
  type Mahasiswa = {
    id: number
    nama: string
    semester: number
  }

  const dataMhs = ref<Mahasiswa[]>([
    {id: 1, nama: "Sauzan", semester: 7},
    {id: 2, nama: "Chanyeol", semester: 6},
    {id: 3, nama: "Kai", semester: 6},
    {id: 4, nama: "Sehun", semester: 7},
  ])

const filteredData = computed(() => {
  return dataMhs.value.filter((mhs) => mhs.nama.toLowerCase().includes(seacrh.value.toLowerCase()))
})

const handleSearch = (val:string) => {
  seacrh.value = val
}
</script>

<template>
  <ion-page>
    <ion-content class="ion-padding">
      <div class="p-8 flex justify-between">
        <ion-title class="">Aplikasi mahasiswa</ion-title>
        <search-bar @search="handleSearch"/>
      </div>
      <div class="p-8 border">
        <ul>
          <!-- header -->
          <li class="grid grid-cols-3 font-bold border-b pb-2">
            <span>ID</span>
            <span>Nama</span>
            <span>Semester</span>
          </li>
          
          <!-- data -->
          <li v-for="mhs in filteredData" :key="mhs.id"
          class="grid grid-cols-3 p-2 border-b">
            <span>{{ mhs.id }}</span>
            <span>{{ mhs.nama }}</span>
            <span>{{ mhs.semester }}</span>
          </li>
        </ul>
      </div>
    </ion-content>
  </ion-page>
</template>
<style scoped>

</style>