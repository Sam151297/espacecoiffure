<template>
  <header class="header">
    <div class="container">
      <div class="logo">
        <h1>Espace Coiffure</h1>
      </div>
      
      <nav class="nav" :class="{ 'nav-open': isMenuOpen }">
        <ul class="nav-list">
          <li><a href="#" @click="navigateTo('home'); closeMenu()">Accueil</a></li>
          <li><a href="#" @click="navigateTo('prestations'); closeMenu()">Nos Prestations</a></li>
          <li><a href="#" @click="navigateTo('equipe'); closeMenu()">Notre Équipe</a></li>
          <li><a href="#" @click="navigateTo('produits'); closeMenu()">Nos Produits</a></li>
        </ul>
      </nav>
      
      <button class="burger-menu" @click="toggleMenu" :class="{ 'active': isMenuOpen }">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
  data() {
    return {
      isMenuOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen
    },
    closeMenu() {
      this.isMenuOpen = false
    },
    navigateTo(page) {
      this.$emit('navigate', page)
    }
  }
}
</script>

<style scoped>
.header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #f1f5f9;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
}

.container {
  width: 100%;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 70px;
}

.logo h1 {
  color: #2d3748;
  font-size: 1.5rem;
  font-weight: 500;
  margin: 0;
  letter-spacing: -0.01em;
}

.nav-list {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: 30px;
}

.nav-list a {
  text-decoration: none;
  color: #4a5568;
  font-weight: 400;
  font-size: 0.95rem;
  transition: color 0.2s ease;
  letter-spacing: 0.01em;
}

.nav-list a:hover {
  color: #2d3748;
}

.burger-menu {
  display: none;
  flex-direction: column;
  background: none;
  border: none;
  cursor: pointer;
  padding: 5px;
}

.burger-menu span {
  width: 25px;
  height: 3px;
  background: #333;
  margin: 3px 0;
  transition: 0.3s;
}

.burger-menu.active span:nth-child(1) {
  transform: rotate(-45deg) translate(-5px, 6px);
}

.burger-menu.active span:nth-child(2) {
  opacity: 0;
}

.burger-menu.active span:nth-child(3) {
  transform: rotate(45deg) translate(-5px, -6px);
}

@media (max-width: 768px) {
  .burger-menu {
    display: flex;
  }
  
  .nav {
    position: fixed;
    top: 70px;
    left: -100%;
    width: 100%;
    height: calc(100vh - 70px);
    background: #fff;
    transition: left 0.3s ease;
  }
  
  .nav-open {
    left: 0;
  }
  
  .nav-list {
    flex-direction: column;
    padding: 50px 20px;
    gap: 20px;
  }
  
  .nav-list a {
    font-size: 1.2rem;
    padding: 15px 0;
    border-bottom: 1px solid #eee;
  }
}
</style>
