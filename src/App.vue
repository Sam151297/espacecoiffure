<template>
  <div id="app">
    <Header @navigate="changePage" />
    <HomePage v-if="currentPage === 'home'" />
    <PrestationsPage v-if="currentPage === 'prestations'" />
    <EquipePage v-if="currentPage === 'equipe'" />
    <ProduitsPage v-if="currentPage === 'produits'" />
  </div>
</template>

<script>
import './style.css'
import Header from './components/Header.vue'
import HomePage from './pages/HomePage.vue'
import PrestationsPage from './pages/PrestationsPage.vue'
import EquipePage from './pages/EquipePage.vue'
import ProduitsPage from './pages/ProduitsPage.vue'

export default {
  name: 'App',
  components: {
    Header,
    HomePage,
    PrestationsPage,
    EquipePage,
    ProduitsPage
  },
  data() {
    return {
      currentPage: 'home'
    }
  },
  methods: {
    changePage(page) {
      this.currentPage = page
    }
  }
}
</script>
