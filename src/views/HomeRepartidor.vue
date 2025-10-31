<template>
  <div class="home-container">
    <header class="home-header">
      <h1>🛵 rappi</h1>
      <div>
        <button class="btn" @click="goTo('/home')">Volver</button>
      </div>
    </header>

    <main class="home-main">
      <h2>Panel del Repartidor</h2>
      <p>Gestiona tus entregas</p>

      <div class="home-options">
        <div class="option-card" @click="goTo('/entregas-disponibles')">
          <i class="fa-solid fa-map-location-dot"></i>
          <h3>Entregas Disponibles</h3>
        </div>

        <div class="option-card" @click="goTo('/historial-entregas')">
          <i class="fa-solid fa-clock-rotate-left"></i>
          <h3>Historial</h3>
        </div>

        <div class="option-card" @click="goTo('/ganancias')">
          <i class="fa-solid fa-wallet"></i>
          <h3>Mis Ganancias</h3>
        </div>

        <div class="option-card" @click="goTo('/perfil-repartidor')">
          <i class="fa-solid fa-user"></i>
          <h3>Mi Perfil</h3>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
const router = useRouter()
const goTo = (path) => router.push(path)
</script>

