<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Prakiraan Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <div v-if="loading" class="loading">
        <ion-spinner name="dots"></ion-spinner>
        <p>Loading...</p>
      </div>

      <div v-else class="cards">
        <ion-card v-for="(w, i) in weatherData" :key="i">
          <ion-card-content>
            <h2>{{ formatTime(w.time) }}</h2>
            <p class="temp">{{ w.temperature_2m.toFixed(1) }}°C</p>
          </ion-card-content>
        </ion-card>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const weatherData = ref([]);
const loading = ref(true);

const formatTime = (t) =>
  new Date(t).toLocaleTimeString("id-ID", {
    hour: "2-digit",
    minute: "2-digit",
  });

onMounted(async () => {
  try {
    const res = await axios.get(
      "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m",
    );
    const times = res.data.hourly.time.slice(0, 10);
    const temps = res.data.hourly.temperature_2m.slice(0, 10);
    weatherData.value = times.map((t, i) => ({
      time: t,
      temperature_2m: temps[i],
    }));
  } catch (err) {
    console.error(err);
  } finally {
    loading.value = false;
  }
});
</script>

<style scoped>
.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 60vh;
  gap: 16px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 16px;
  max-width: 1000px;
  margin: 0 auto;
}

ion-card {
  margin: 0;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;
}

ion-card:hover {
  transform: translateY(-2px);
}

h2 {
  font-size: 22px;
  font-weight: bold;
  color: #2c3e50;
  margin: 0 0 8px 0;
}

.temp {
  font-size: 36px;
  font-weight: 800;
  color: #3498db;
  margin: 0;
}

@media (max-width: 768px) {
  .cards {
    grid-template-column: 1fr;
  }
}
</style>
