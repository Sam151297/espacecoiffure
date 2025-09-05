<template>
  <div class="produits-page">
    <div class="page-header">
      <div class="container">
        <h1>Nos Produits & Partenaires</h1>
        <p>Découvrez les marques professionnelles que nous utilisons et recommandons</p>
      </div>
    </div>

    <section class="produits-section">
      <div class="container">
        <!-- Marques Partenaires -->
        <div class="marques-section">
          <h2>Nos Marques Partenaires</h2>
          <div class="marques-grid">
            <div class="marque-card">
              <div class="marque-logo">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=100&fit=crop" alt="Eugene Perma">
              </div>
              <h3>Eugene Perma</h3>
              <p>Description de la marque</p>
              <div class="marque-specialites">
                <span>Coloration</span>
                <span>Soins</span>
                <span>Styling</span>
              </div>
            </div>

            <div class="marque-card">
              <div class="marque-logo">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=100&fit=crop" alt="L'Oréal">
              </div>
              <h3>L'Oréal</h3>
              <p>Description de la marque</p>
              <div class="marque-specialites">
                <span>Soins</span>
                <span>Masques</span>
                <span>Protection</span>
              </div>
            </div>

            <div class="marque-card">
              <div class="marque-logo">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=100&fit=crop" alt="Marque 3">
              </div>
              <h3>Marque 3</h3>
              <p>Description de la marque</p>
              <div class="marque-specialites">
                <span>Coloration</span>
                <span>Lissage</span>
                <span>Volume</span>
              </div>
            </div>

            <div class="marque-card">
              <div class="marque-logo">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=100&fit=crop" alt="Marque 4">
              </div>
              <h3>Marque 4</h3>
              <p>Description de la marque</p>
              <div class="marque-specialites">
                <span>Soins</span>
                <span>Styling</span>
                <span>Protection</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Produits Recommandés -->
        <div class="produits-recommandes">
          <h2>Produits Recommandés</h2>
          <div class="produits-grid">
            <div class="produit-card">
              <div class="produit-image">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=200&fit=crop" alt="Shampooing Kérastase">
              </div>
              <div class="produit-info">
                <h3>Shampooing Kérastase</h3>
                <p class="produit-description">Shampooing doux pour cheveux colorés</p>
                <p class="produit-prix">24,90€</p>
                <button class="btn-commander">Commander</button>
              </div>
            </div>

            <div class="produit-card">
              <div class="produit-image">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=200&fit=crop" alt="Masque L'Oréal">
              </div>
              <div class="produit-info">
                <h3>Masque L'Oréal Professionnel</h3>
                <p class="produit-description">Masque réparateur pour cheveux abîmés</p>
                <p class="produit-prix">18,50€</p>
                <button class="btn-commander">Commander</button>
              </div>
            </div>

            <div class="produit-card">
              <div class="produit-image">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=200&fit=crop" alt="Sérum Redken">
              </div>
              <div class="produit-info">
                <h3>Sérum Redken</h3>
                <p class="produit-description">Sérum lissant et brillant</p>
                <p class="produit-prix">32,00€</p>
                <button class="btn-commander">Commander</button>
              </div>
            </div>

            <div class="produit-card">
              <div class="produit-image">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=200&h=200&fit=crop" alt="Spray Matrix">
              </div>
              <div class="produit-info">
                <h3>Spray Matrix</h3>
                <p class="produit-description">Spray protecteur thermique</p>
                <p class="produit-prix">16,90€</p>
                <button class="btn-commander">Commander</button>
              </div>
            </div>
          </div>
        </div>

        <!-- Conseils d'utilisation -->
        <div class="conseils-section">
          <h2>Conseils d'Utilisation</h2>
          <div class="conseils-grid">
            <div class="conseil-item">
              <div class="conseil-icon">💧</div>
              <h3>Shampooing</h3>
              <p>Utilisez un shampooing adapté à votre type de cheveux. Laissez agir 2-3 minutes avant de rincer.</p>
            </div>
            <div class="conseil-item">
              <div class="conseil-icon">🧴</div>
              <h3>Masques</h3>
              <p>Appliquez le masque sur cheveux essorés, laissez poser 10-15 minutes puis rincez abondamment.</p>
            </div>
            <div class="conseil-item">
              <div class="conseil-icon">🌡️</div>
              <h3>Protection Thermique</h3>
              <p>Appliquez toujours un spray protecteur avant l'utilisation d'outils chauffants.</p>
            </div>
            <div class="conseil-item">
              <div class="conseil-icon">✨</div>
              <h3>Sérums</h3>
              <p>Utilisez quelques gouttes de sérum sur cheveux humides pour un effet optimal.</p>
            </div>
          </div>
        </div>

        <!-- Contact pour commandes -->
        <div class="contact-section">
          <div class="contact-card">
            <h3>Commandes & Conseils</h3>
            <p>Besoin de conseils personnalisés ou souhaitez commander des produits ?</p>
            <p>N'hésitez pas à nous contacter lors de votre prochaine visite ou par téléphone.</p>
            <div class="contact-info">
              <div class="contact-item">
                <strong>📞 Téléphone :</strong> 01 23 45 67 89
              </div>
              <div class="contact-item">
                <strong>📧 Email :</strong> contact@espacecoiffure.fr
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
  name: 'ProduitsPage'
}
</script>

<style scoped>
.produits-page {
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

.produits-section {
  padding: 80px 0;
  background: #f8f9fa;
}

.marques-section, .produits-recommandes, .conseils-section {
  margin-bottom: 80px;
}

.marques-section h2, .produits-recommandes h2, .conseils-section h2 {
  text-align: center;
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 50px;
}

.marques-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
}

.marque-card {
  background: white;
  padding: 30px;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
}

.marque-card:hover {
  transform: translateY(-5px);
}

.marque-logo {
  margin-bottom: 20px;
}

.marque-logo img {
  width: 120px;
  height: 60px;
  object-fit: contain;
  border-radius: 8px;
}

.marque-card h3 {
  color: #333;
  font-size: 1.3rem;
  margin-bottom: 15px;
}

.marque-card p {
  color: #666;
  line-height: 1.6;
  margin-bottom: 20px;
}

.marque-specialites {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
}

.marque-specialites span {
  background: #6c757d;
  color: white;
  padding: 5px 12px;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
}

.produits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
}

.produit-card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
}

.produit-card:hover {
  transform: translateY(-5px);
}

.produit-image {
  height: 200px;
  overflow: hidden;
}

.produit-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.produit-info {
  padding: 20px;
}

.produit-info h3 {
  color: #333;
  font-size: 1.2rem;
  margin-bottom: 10px;
}

.produit-description {
  color: #666;
  margin-bottom: 15px;
  font-size: 0.9rem;
}

.produit-prix {
  color: #6c757d;
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 15px;
}

.btn-commander {
  background: #6c757d;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.3s ease;
  width: 100%;
}

.btn-commander:hover {
  background: #495057;
}

.conseils-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
}

.conseil-item {
  background: white;
  padding: 30px;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
}

.conseil-icon {
  font-size: 3rem;
  margin-bottom: 20px;
}

.conseil-item h3 {
  color: #333;
  font-size: 1.3rem;
  margin-bottom: 15px;
}

.conseil-item p {
  color: #666;
  line-height: 1.6;
}

.contact-section {
  background: white;
  padding: 60px 40px;
  border-radius: 20px;
  text-align: center;
}

.contact-card h3 {
  color: #333;
  font-size: 2rem;
  margin-bottom: 20px;
}

.contact-card p {
  color: #666;
  line-height: 1.6;
  margin-bottom: 15px;
}

.contact-info {
  margin-top: 30px;
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}

.contact-item {
  color: #333;
  font-size: 1.1rem;
}

@media (max-width: 768px) {
  .marques-grid, .produits-grid, .conseils-grid {
    grid-template-columns: 1fr;
  }
  
  .contact-info {
    flex-direction: column;
    gap: 20px;
  }
  
  .page-header h1 {
    font-size: 2.2rem;
  }
}
</style>
