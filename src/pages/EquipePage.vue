<template>
  <div class="equipe-page">
    <div class="page-header">
      <div class="container">
        <h1>Notre Équipe</h1>
        <p>Une équipe expérimentée, professionnelle et dynamique à votre service</p>
      </div>
    </div>

    <section class="equipe-section">
      <div class="container">
        <div class="equipe-grid">
          <!-- Directrice -->
          <div class="membre-equipe featured">
            <div class="membre-image">
              <img src="https://images.unsplash.com/photo-1580618672591-eb180b1a973f?w=300&h=300&fit=crop" alt="Sophie Martin">
              <div class="membre-badge">Directrice</div>
            </div>
            <div class="membre-info">
              <h3>Christelle Touati</h3>
              <p class="membre-role">Directrice & Coiffeuse</p>
              <p class="membre-description">
                ta description...
              </p>
              <div class="membre-specialites">
                <span class="specialite">Coupe homme</span>
                <span class="specialite">Coloration</span>
                <span class="specialite">Coiffures mariage</span>
              </div>
            </div>
          </div>

          <!-- Coiffeuse Senior -->
          <div class="membre-equipe">
            <div class="membre-image">
              <img src="https://images.unsplash.com/photo-1580618672591-eb180b1a973f?w=300&h=300&fit=crop" alt="Sophie Martin">
            </div>
            <div class="membre-info">
              <h3>Virginie Leroy</h3>
              <p class="membre-role">Coiffeuse Senior</p>
              <p class="membre-description">
                description
              </p>
              <div class="membre-specialites">
                <span class="specialite">Coloriste</span>
                <span class="specialite">Coupe homme</span>
              </div>
            </div>
          </div>

          <!-- Coiffeuse -->
          <div class="membre-equipe">
            <div class="membre-image">
              <img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=300&h=300&fit=crop" alt="Julie Moreau">
            </div>
            <div class="membre-info">
              <h3>Jean Michel Coiffeur</h3>
              <p class="membre-role">Coiffeur</p>
              <p class="membre-description">
                Jean Michel, jeune et dynamique, apporte une touche moderne au salon. 
                Il se spécialise dans les coupes courtes et les colorations fashion.
              </p>
              <div class="membre-specialites">
                <span class="specialite">Coupes courtes</span>
                <span class="specialite">Couleurs fashion</span>
                <span class="specialite">Coiffures soirée</span>
              </div>
            </div>
          </div>

        </div>

        <!-- Section valeurs -->
        <div class="valeurs-section">
          <h2>Nos Valeurs</h2>
          <div class="valeurs-grid">
            <div class="valeur-item">
              <div class="valeur-icon">💇‍♀️</div>
              <h3>Expertise</h3>
              <p>Formation continue et maîtrise des dernières techniques</p>
            </div>
            <div class="valeur-item">
              <div class="valeur-icon">🤝</div>
              <h3>Écoute</h3>
              <p>Nous prenons le temps de comprendre vos besoins</p>
            </div>
            <div class="valeur-item">
              <div class="valeur-icon">✨</div>
              <h3>Qualité</h3>
              <p>Utilisation de produits professionnels de haute qualité</p>
            </div>
            <div class="valeur-item">
              <div class="valeur-icon">😊</div>
              <h3>Convivialité</h3>
              <p>Une ambiance chaleureuse et détendue</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'EquipePage'
}
</script>

<style scoped>
.equipe-page {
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

.equipe-section {
  padding: 80px 0;
  background: #f8f9fa;
}

.equipe-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 40px;
  margin-bottom: 80px;
}

.membre-equipe {
  background: white;
  border-radius: 20px;
  padding: 30px;
  text-align: center;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
}

.membre-equipe:hover {
  transform: translateY(-5px);
}

.membre-equipe.featured {
  grid-column: span 2;
  display: flex;
  align-items: center;
  gap: 30px;
  text-align: left;
}

.membre-image {
  position: relative;
  margin-bottom: 20px;
}

.membre-equipe.featured .membre-image {
  margin-bottom: 0;
  flex-shrink: 0;
}

.membre-image img {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid #6c757d;
}

.membre-badge {
  position: absolute;
  top: -10px;
  right: -10px;
  background: #6c757d;
  color: white;
  padding: 5px 15px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.membre-info h3 {
  color: #333;
  font-size: 1.5rem;
  margin-bottom: 5px;
}

.membre-role {
  color: #6c757d;
  font-weight: 600;
  margin-bottom: 15px;
}

.membre-description {
  color: #666;
  line-height: 1.6;
  margin-bottom: 20px;
}

.membre-specialites {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
}

.membre-equipe.featured .membre-specialites {
  justify-content: flex-start;
}

.specialite {
  background: #f0f0f0;
  color: #333;
  padding: 5px 12px;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
}

.valeurs-section {
  background: white;
  padding: 60px 40px;
  border-radius: 20px;
  text-align: center;
}

.valeurs-section h2 {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 50px;
}

.valeurs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 40px;
}

.valeur-item {
  padding: 20px;
}

.valeur-icon {
  font-size: 3rem;
  margin-bottom: 20px;
}

.valeur-item h3 {
  color: #333;
  font-size: 1.3rem;
  margin-bottom: 15px;
}

.valeur-item p {
  color: #666;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .membre-equipe.featured {
    grid-column: span 1;
    flex-direction: column;
    text-align: center;
  }
  
  .membre-equipe.featured .membre-specialites {
    justify-content: center;
  }
  
  .equipe-grid {
    grid-template-columns: 1fr;
  }
  
  .valeurs-grid {
    grid-template-columns: 1fr;
  }
  
  .page-header h1 {
    font-size: 2.2rem;
  }
}
</style>
