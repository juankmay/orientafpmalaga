<script>
  const colors = {
    verde: '#009639',
    verdeOscuro: '#007A33',
    verdeClaro: '#E8F5E9'
  };
</script>

<div class="container">
  <div class="content">
    <!-- Logo Junta de Andalucía -->
    <div class="logo">
      <svg width="60" height="60" viewBox="0 0 100 100" fill="{colors.verde}">
        <circle cx="50" cy="50" r="45" />
        <text x="50" y="65" font-size="50" fill="white" text-anchor="middle" font-weight="bold">FP</text>
      </svg>
    </div>

    <h1>Orienta FP Málaga</h1>
    <p class="subtitle">
      Descubre tu camino en la Formación Profesional
    </p>

    <div class="features">
      <div class="feature">
        <span class="icon">📚</span>
        <span>+20 Familias Profesionales</span>
      </div>
      <div class="feature">
        <span class="icon">✅</span>
        <span>15 Preguntas Sencillas</span>
      </div>
      <div class="feature">
        <span class="icon">🎯</span>
        <span>Resultados Inmediatos</span>
      </div>
    </div>

    <a href="/test" class="btn-primary">
      Comenzar Test de Orientación
    </a>

    <p class="info">
      Test gratuito y confidencial para estudiantes de 4º ESO
    </p>
  </div>
</div>

<style>
  .container {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    background: linear-gradient(135deg, #E8F5E9 0%, #ffffff 100%);
  }

  .content {
    max-width: 600px;
    text-align: center;
    background: white;
    padding: 3rem 2rem;
    border-radius: 16px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  }

  .logo {
    margin-bottom: 1.5rem;
  }

  h1 {
    font-size: 2.5rem;
    color: #009639;
    margin: 0 0 1rem 0;
    font-weight: 700;
  }

  .subtitle {
    font-size: 1.25rem;
    color: #333;
    margin: 0 0 2rem 0;
    line-height: 1.6;
  }

  .features {
    display: flex;
    gap: 1.5rem;
    margin-bottom: 2rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  .feature {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    flex: 1;
    min-width: 140px;
  }

  .icon {
    font-size: 2rem;
  }

  .feature span:last-child {
    font-size: 0.9rem;
    color: #616161;
  }

  .btn-primary {
    display: inline-block;
    background: #009639;
    color: white;
    padding: 1rem 2.5rem;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 600;
    font-size: 1.1rem;
    transition: all 0.3s ease;
    box-shadow: 0 4px 12px rgba(0, 150, 57, 0.3);
  }

  .btn-primary:hover {
    background: #007A33;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 150, 57, 0.4);
  }

  .info {
    margin-top: 2rem;
    font-size: 0.9rem;
    color: #757575;
  }

  @media (max-width: 600px) {
    h1 {
      font-size: 2rem;
    }

    .subtitle {
      font-size: 1.1rem;
    }

    .content {
      padding: 2rem 1.5rem;
    }

    .features {
      flex-direction: column;
      gap: 1rem;
    }
  }
</style>