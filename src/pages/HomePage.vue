<template>
  <div class="home-page">
    <!-- Hero Section -->
    <section class="hero" ref="heroSection">
      <div class="hero-background">
        <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?w=1920&h=1080&fit=crop" alt="Salon de coiffure moderne">
        <div class="hero-overlay"></div>
      </div>
      <div class="hero-content" :class="{ 'animate': isVisible }">
        <h1 class="hero-title">Espace Coiffure</h1>
        <p class="hero-subtitle">Une équipe expérimentée, professionnelle et dynamique</p>
        <div class="hero-buttons">
          <a href="https://rendezvous.pcscloud.net/RendezVous2"><button class="cta-button primary">Prendre rendez-vous</button></a>
          <button class="cta-button secondary">Découvrir nos services</button>
        </div>
      </div>
      <div class="scroll-indicator">
        <div class="scroll-arrow"></div>
      </div>
    </section>

    <!-- Horaires Section -->
    <section class="horaires" ref="horairesSection">
      <div class="container">
        <h2 class="section-title" :class="{ 'animate': horairesVisible }">Nos Horaires</h2>
        <div class="horaires-grid">
          <div class="horaire-item" :class="{ 'animate': horairesVisible }" style="animation-delay: 0.1s">
            <div class="horaire-icon"></div>
            <h3>Mardi - Mercredi</h3>
            <p>9h - 19h</p>
          </div>
          <div class="horaire-item" :class="{ 'animate': horairesVisible }" style="animation-delay: 0.2s">
            <div class="horaire-icon"></div>
            <h3>Jeudi Nocturne</h3>
            <p>Jusqu'à 20h</p>
          </div>
          <div class="horaire-item" :class="{ 'animate': horairesVisible }" style="animation-delay: 0.3s">
            <div class="horaire-icon"></div>
            <h3>Vendredi</h3>
            <p>8h - 19h</p>
          </div>
          <div class="horaire-item" :class="{ 'animate': horairesVisible }" style="animation-delay: 0.4s">
            <div class="horaire-icon"></div>
            <h3>Samedi</h3>
            <p>8h - 16h</p>
          </div>
        </div>
        <a href="https://rendezvous.pcscloud.net/RendezVous2"><div class="rdv-info" :class="{ 'animate': horairesVisible }" style="animation-delay: 0.5s">
          <h3>Prise de rendez-vous : 24h/24</h3>
          <p>Réservez votre créneau en ligne ou par téléphone</p>
        </div>
        </a>
      </div>
    </section>

    <!-- Services Preview -->
    <section class="services-preview" ref="servicesSection">
      <div class="container">
        <h2 class="section-title" :class="{ 'animate': servicesVisible }">Nos Services</h2>
        <div class="services-grid">
          <div class="service-card" :class="{ 'animate': servicesVisible }" style="animation-delay: 0.1s">
            <div class="service-image">
              <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?w=400&h=300&fit=crop" alt="Coupe femme">
              <div class="service-overlay">
                <button class="service-btn">En savoir plus</button>
              </div>
            </div>
            <div class="service-content">
              <h3>Coupes & Coiffures</h3>
              <p>Coupes modernes et tendances pour tous les styles</p>
            </div>
          </div>
          <div class="service-card" :class="{ 'animate': servicesVisible }" style="animation-delay: 0.2s">
            <div class="service-image">
              <img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?w=400&h=300&fit=crop" alt="Coloration">
              <div class="service-overlay">
                <button class="service-btn">En savoir plus</button>
              </div>
            </div>
            <div class="service-content">
              <h3>Coloration</h3>
              <p>Techniques de coloration professionnelles</p>
            </div>
          </div>
          <div class="service-card" :class="{ 'animate': servicesVisible }" style="animation-delay: 0.3s">
            <div class="service-image">
              <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=400&h=300&fit=crop" alt="Soins">
              <div class="service-overlay">
                <button class="service-btn">En savoir plus</button>
              </div>
            </div>
            <div class="service-content">
              <h3>Soins & Traitements</h3>
              <p>Soins capillaires adaptés à vos besoins</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'HomePage',
  data() {
    return {
      isVisible: false,
      horairesVisible: false,
      servicesVisible: false
    }
  },
  mounted() {
    this.animateOnScroll()
    window.addEventListener('scroll', this.animateOnScroll)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.animateOnScroll)
  },
  methods: {
    animateOnScroll() {
      const heroSection = this.$refs.heroSection
      const horairesSection = this.$refs.horairesSection
      const servicesSection = this.$refs.servicesSection
      
      if (heroSection) {
        const heroRect = heroSection.getBoundingClientRect()
        this.isVisible = heroRect.top < window.innerHeight && heroRect.bottom > 0
      }
      
      if (horairesSection) {
        const horairesRect = horairesSection.getBoundingClientRect()
        this.horairesVisible = horairesRect.top < window.innerHeight * 0.8
      }
      
      if (servicesSection) {
        const servicesRect = servicesSection.getBoundingClientRect()
        this.servicesVisible = servicesRect.top < window.innerHeight * 0.8
      }
    }
  }
}
</script>

<style scoped>
.home-page {
  padding-top: 0;
}

/* Hero Section */
.hero {
  position: relative;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -2;
}

.hero-background img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(0,0,0,0.6) 0%, rgba(0,0,0,0.3) 100%);
  z-index: -1;
}

.hero-content {
  text-align: center;
  color: #000000;
  max-width: 800px;
  padding: 40px 30px;
  opacity: 0;
  transform: translateY(50px);
  transition: all 1s ease;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.hero-content.animate {
  opacity: 1;
  transform: translateY(0);
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 300;
  margin-bottom: 24px;
  text-shadow: none;
  color: #000000;
  letter-spacing: -0.02em;
}

.hero-subtitle {
  font-size: 1.25rem;
  margin-bottom: 48px;
  text-shadow: none;
  color: #000000;
  font-weight: 300;
  letter-spacing: 0.01em;
}

.hero-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.cta-button {
  padding: 16px 32px;
  font-size: 0.95rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-weight: 500;
  border: 1px solid transparent;
  letter-spacing: 0.01em;
}

.cta-button.primary {
  background: #6c757d;
  color: white;
  border-color: #6c757d;
}

.cta-button.primary:hover {
  background: #495057;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(108, 117, 125, 0.2);
}

.cta-button.secondary {
  background: transparent;
  color: #000000;
  border-color: #000000;
}

.cta-button.secondary:hover {
  background: #000000;
  color: white;
  transform: translateY(-1px);
}

.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  animation: bounce 2s infinite;
}

.scroll-arrow {
  width: 30px;
  height: 30px;
  border-right: 3px solid white;
  border-bottom: 3px solid white;
  transform: rotate(45deg);
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateX(-50%) translateY(0);
  }
  40% {
    transform: translateX(-50%) translateY(-10px);
  }
  60% {
    transform: translateX(-50%) translateY(-5px);
  }
}

/* Sections */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.section-title {
  text-align: center;
  font-size: 2.5rem;
  color: #2d3748;
  margin-bottom: 64px;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease;
  font-weight: 400;
  letter-spacing: -0.02em;
}

.section-title.animate {
  opacity: 1;
  transform: translateY(0);
}

/* Horaires Section */
.horaires {
  padding: 100px 0;
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
}

.horaires-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
  margin-bottom: 60px;
}

.horaire-item {
  background: white;
  padding: 32px 24px;
  border-radius: 0px 0px 8px 8px ;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.6s ease;
  position: relative;
  border: 1px solid #f1f5f9;
}

.horaire-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: #6c757d;
}

.horaire-item.animate {
  opacity: 1;
  transform: translateY(0);
}

.horaire-icon {
  font-size: 2rem;
  margin-bottom: 16px;
  opacity: 0.7;
}

.horaire-item h3 {
  color: #2d3748;
  margin-bottom: 12px;
  font-size: 1.2rem;
  font-weight: 500;
}

.horaire-item p {
  color: #718096;
  font-size: 1rem;
  font-weight: 400;
}

.rdv-info {
  background: #6c757d;
  color: white;
  padding: 32px;
  border-radius: 8px;
  text-align: center;
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.6s ease;
  box-shadow: 0 2px 8px rgba(108, 117, 125, 0.15);
}

.rdv-info:hover {
background: #a8abae;
cursor: pointer;
}

.rdv-info.animate {
  opacity: 1;
  transform: translateY(0);
}

.rdv-info h3 {
  font-size: 1.5rem;
  margin-bottom: 12px;
  font-weight: 500;
}

.rdv-info p {
  font-size: 1rem;
  opacity: 0.9;
  font-weight: 300;
}

/* Services Section */
.services-preview {
  padding: 100px 0;
  background: white;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 40px;
}

.service-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.6s ease;
  position: relative;
  border: 1px solid #f1f5f9;
}

.service-card.animate {
  opacity: 1;
  transform: translateY(0);
}

.service-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
}

.service-image {
  position: relative;
  height: 250px;
  overflow: hidden;
}

.service-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.service-card:hover .service-image img {
  transform: scale(1.1);
}

.service-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(108, 117, 125, 0.8), rgba(73, 80, 87, 0.8));
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.service-card:hover .service-overlay {
  opacity: 1;
}

.service-btn {
  background: white;
  color: #6c757d;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.service-btn:hover {
  background: #6c757d;
  color: white;
  transform: scale(1.05);
}

.service-content {
  padding: 24px;
}

.service-content h3 {
  color: #2d3748;
  font-size: 1.25rem;
  margin-bottom: 12px;
  font-weight: 500;
}

.service-content p {
  color: #718096;
  line-height: 1.6;
  font-size: 0.95rem;
  font-weight: 400;
}

/* Responsive */
@media (max-width: 768px) {
  .hero-title {
    font-size: 3rem;
  }
  
  .hero-subtitle {
    font-size: 1.2rem;
  }
  
  .hero-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .cta-button {
    width: 200px;
  }
  
  .section-title {
    font-size: 2.2rem;
  }
  
  .horaires-grid {
    grid-template-columns: 1fr;
  }
  
  .services-grid {
    grid-template-columns: 1fr;
  }
  
  .horaire-item {
    padding: 30px 20px;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 2.5rem;
  }
  
  .hero-subtitle {
    font-size: 1rem;
  }
  
  .section-title {
    font-size: 1.8rem;
  }
}
</style>
