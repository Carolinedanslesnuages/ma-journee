<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <a class="evitement" href="#contenu">Aller au contenu</a>
  <header class="entete">
    <div class="conteneur">
      <RouterLink to="/" class="nom-service">MA JOURNÉE</RouterLink>
      <p class="baseline">
        
      </p>
    </div>
  </header>
  <main id="contenu" class="conteneur contenu" tabindex="-1">
    <RouterView />
  </main>
  <footer class="pied">
    <div class="conteneur">
      <p>MA JOURNÉE</p>
    </div>
  </footer>
</template>
