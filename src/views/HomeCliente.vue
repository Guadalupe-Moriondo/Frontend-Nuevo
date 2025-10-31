<template>
  <div class="home-container">
    <header class="home-header">
      <h1>🛵 rappi</h1>
      <div>
        <button class="btn" @click="goTo('/home')">Volver</button>
      </div>
    </header>

    <main class="home-main">
      <h2>Panel del Cliente</h2>
      <p>Selecciona lo que deseas hacer</p>

      <div class="home-options">
        <div class="option-card" @click="goTo('/buscar-restaurantes')">
          <i class="fa-solid fa-utensils"></i>
          <h3>Buscar Restaurantes</h3>
        </div>

        <div class="option-card" @click="goTo('/carrito')">
          <i class="fa-solid fa-cart-shopping"></i>
          <h3>Mi Carrito</h3>
        </div>

        <div class="option-card" @click="goTo('/pedidos')">
          <i class="fa-solid fa-receipt"></i>
          <h3>Historial de Pedidos</h3>
        </div>

        <div class="option-card" @click="goTo('/favoritos')">
          <i class="fa-solid fa-heart"></i>
          <h3>Favoritos</h3>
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


