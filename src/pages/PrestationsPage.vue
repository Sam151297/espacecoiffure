<template>
  <div class="prestations-page">
    <div class="page-header">
      <div class="container">
        <h1>Nos Prestations</h1>
        <p>Découvrez notre gamme complète de services de coiffure</p>
      </div>
    </div>

    <section class="prestations-section">
      <div class="container">
        <div class="prestations-grid">
          <!-- Coupes & Coiffures -->
          <div class="prestation-category">
            <h2>Coupes & Coiffures</h2>
            <div class="prestations-list">
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Coupe Femme</h3>
                  <p>ta description...</p>
                  <span class="price">À partir de ...€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?w=200&h=150&fit=crop" alt="Coupe femme">
              </div>
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Coupe Homme</h3>
                  <p>ta description...</p>
                  <span class="price">À partir de ...€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1?w=200&h=150&fit=crop" alt="Coupe homme">
              </div>
              
            </div>
          </div>

          <!-- Coloration -->
          <div class="prestation-category">
            <h2>Coloration</h2>
            <div class="prestations-list">
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Coloration Complète</h3>
                  <p>ta description...</p>
                  <span class="price">À partir de ...€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?w=200&h=150&fit=crop" alt="Coloration">
              </div>
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Mèches & Balayage</h3>
                  <p>ta description...</p>
                  <span class="price">À partir de ...€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?w=200&h=150&fit=crop" alt="Mèches">
              </div>
              
            </div>
          </div>

          <!-- Soins -->
          <div class="prestation-category">
            <h2>Soins & Traitements</h2>
            <div class="prestations-list">
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Shampooing & Brushing</h3>
                  <p>ta description...</p>
                  <span class="price">À partir de ...€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1594736797933-d0401ba2fe65?w=200&h=150&fit=crop" alt="Brushing">
              </div>
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Soin Hydratant</h3>
                  <p>Soin profond pour cheveux secs et abîmés</p>
                  <span class="price">À partir de 40€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?w=200&h=150&fit=crop" alt="Soin">
              </div>
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Lissage Brésilien</h3>
                  <p>Lissage professionnel pour cheveux lisses et brillants</p>
                  <span class="price">À partir de 120€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?w=200&h=150&fit=crop" alt="Lissage">
              </div>
            </div>
          </div>

          <!-- Coiffures Spéciales -->
          <div class="prestation-category">
            <h2>Coiffures Spéciales</h2>
            <div class="prestations-list">
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Coiffure Mariage</h3>
                  <p>Coiffure de mariée et accompagnement pour votre grand jour</p>
                  <span class="price">À partir de 80€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1519741497674-611481863552?w=200&h=150&fit=crop" alt="Mariage">
              </div>
              <div class="prestation-item">
                <div class="prestation-info">
                  <h3>Coiffure Soirée</h3>
                  <p>Coiffure élégante pour vos événements spéciaux</p>
                  <span class="price">À partir de 50€</span>
                </div>
                <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?w=200&h=150&fit=crop" alt="Soirée">
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'PrestationsPage'
}
</script>

<style scoped>
.prestations-page {
  padding-top: 70px;
}

.page-header {
  background: linear-gradient(135deg, #6c757d 0%, #495057 100%);
  padding: 80px 0;
  text-align: center;
  color: white;
}

.page-header h1 {
  font-size: 3rem;
  margin-bottom: 20px;
}

.page-header p {
  font-size: 1.2rem;
  opacity: 0.9;
}

.prestations-section {
  padding: 80px 0;
  background: #f8f9fa;
}

.prestations-grid {
  display: grid;
  gap: 60px;
}

.prestation-category h2 {
  font-size: 2.2rem;
  color: #333;
  margin-bottom: 40px;
  text-align: center;
  position: relative;
}

.prestation-category h2::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 3px;
  background: #6c757d;
}

.prestations-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
}

.prestation-item {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px;
}

.prestation-item:hover {
  transform: translateY(-5px);
}

.prestation-info {
  flex: 1;
}

.prestation-info h3 {
  color: #333;
  font-size: 1.3rem;
  margin-bottom: 10px;
}

.prestation-info p {
  color: #666;
  line-height: 1.6;
  margin-bottom: 15px;
}

.price {
  background: #6c757d;
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 0.9rem;
}

.prestation-item img {
  width: 120px;
  height: 90px;
  object-fit: cover;
  border-radius: 10px;
}

@media (max-width: 768px) {
  .prestation-item {
    flex-direction: column;
    text-align: center;
  }
  
  .prestation-item img {
    width: 100%;
    height: 150px;
  }
  
  .prestations-list {
    grid-template-columns: 1fr;
  }
  
  .page-header h1 {
    font-size: 2.2rem;
  }
}
</style>
