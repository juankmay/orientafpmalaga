<script>
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  
  let resultados = [];
  let Chart;
  let chartCanvas;
  let chartInstance;

  onMount(async () => {
    // Cargar resultados del localStorage
    const stored = localStorage.getItem('resultados');
    
    if (!stored) {
      // Si no hay resultados, redirigir al test
      goto('/test');
      return;
    }
    
    resultados = JSON.parse(stored);
    
    // Importar Chart.js dinámicamente
    const ChartModule = await import('chart.js/auto');
    Chart = ChartModule.default;
    
    // Crear gráfico radar
    createChart();
  });
  
  function createChart() {
    if (!chartCanvas || !Chart) return;
    
    const ctx = chartCanvas.getContext('2d');
    
    // Destruir gráfico anterior si existe
    if (chartInstance) {
      chartInstance.destroy();
    }
    
    chartInstance = new Chart(ctx, {
      type: 'radar',
      data: {
        labels: resultados.map(r => r.nombre),
        datasets: [{
          label: 'Afinidad (%)',
          data: resultados.map(r => r.porcentaje),
          fill: true,
          backgroundColor: 'rgba(0, 150, 57, 0.2)',
          borderColor: 'rgb(0, 150, 57)',
          pointBackgroundColor: 'rgb(0, 150, 57)',
          pointBorderColor: '#fff',
          pointHoverBackgroundColor: '#fff',
          pointHoverBorderColor: 'rgb(0, 150, 57)',
          pointRadius: 6,
          pointHoverRadius: 8,
          borderWidth: 3
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: true,
        scales: {
          r: {
            beginAtZero: true,
            max: 100,
            ticks: {
              stepSize: 20,
              font: {
                size: 12
              }
            },
            pointLabels: {
              font: {
                size: 11,
                weight: '500'
              },
              color: '#212121'
            },
            grid: {
              color: 'rgba(0, 0, 0, 0.1)'
            },
            angleLines: {
              color: 'rgba(0, 0, 0, 0.1)'
            }
          }
        },
        plugins: {
          legend: {
            display: false
          },
          tooltip: {
            backgroundColor: 'rgba(0, 0, 0, 0.8)',
            padding: 12,
            titleFont: {
              size: 14,
              weight: 'bold'
            },
            bodyFont: {
              size: 13
            },
            callbacks: {
              label: function(context) {
                return `Afinidad: ${context.parsed.r}%`;
              }
            }
          }
        }
      }
    });
  }
  
  function repetirTest() {
    localStorage.removeItem('resultados');
    goto('/test');
  }
  
  function descargarPDF() {
    alert('Función de descarga PDF próximamente disponible');
  }
  
  // Datos de ejemplo de ciclos (luego integraremos los reales)
  const ciclosRecomendados = [
    {
      nombre: 'Sistemas microinformáticos y redes',
      nivel: 'Grado Medio',
      familia: 'Informática y Comunicaciones',
      centros: 18
    },
    {
      nombre: 'Desarrollo de aplicaciones web',
      nivel: 'Grado Superior',
      familia: 'Informática y Comunicaciones',
      centros: 12
    }
  ];
</script>

<svelte:head>
  <title>Tus Resultados - Orienta FP Málaga</title>
</svelte:head>

<div class="results-container">
  <div class="results-header">
    <a href="/" class="back-link">← Inicio</a>
    <button class="btn-link" on:click={repetirTest}>
      🔄 Repetir test
    </button>
  </div>

  {#if resultados.length > 0}
    <div class="results-card">
      <!-- Cabecera de felicitación -->
      <div class="congrats">
        <div class="emoji-container">
          <span class="emoji">🎉</span>
        </div>
        <h1>¡Resultados de tu Test!</h1>
        <p class="subtitle">Hemos analizado tus respuestas y estas son las familias profesionales más afines a tu perfil</p>
      </div>

      <!-- Resultado Principal -->
      <div class="main-result">
        <p class="label">Tu perfil se alinea principalmente con:</p>
        <h2 class="familia-principal">{resultados[0].nombre}</h2>
        <div class="afinidad-badge">
          <span class="badge-icon">🎯</span>
          Afinidad: {resultados[0].porcentaje}%
        </div>
        <p class="descripcion">
          Esta familia profesional incluye ciclos formativos relacionados con 
          {resultados[0].nombre.toLowerCase()}.
        </p>
      </div>

      <!-- Gráfico Radar -->
      <div class="chart-section">
        <h3>Tu Perfil Profesional</h3>
        <p class="chart-description">
          Visualiza tu afinidad con las 5 familias profesionales más compatibles
        </p>
        <div class="chart-container">
          <canvas bind:this={chartCanvas}></canvas>
        </div>
      </div>

      <!-- Top 5 Familias -->
      <div class="top-familias">
        <h3>Top 5 Familias Profesionales</h3>
        <div class="familias-list">
          {#each resultados as familia, index}
            <div class="familia-item" style="animation-delay: {index * 0.1}s">
              <div class="familia-header">
                <div class="ranking-badge">#{index + 1}</div>
                <span class="familia-nombre">{familia.nombre}</span>
              </div>
              <div class="barra-container">
                <div 
                  class="barra-fill" 
                  style="width: {familia.porcentaje}%; animation-delay: {index * 0.1 + 0.3}s"
                ></div>
                <span class="puntuacion">{familia.porcentaje}%</span>
              </div>
            </div>
          {/each}
        </div>
      </div>

      <!-- Ciclos Recomendados -->
      <div class="ciclos-section">
        <h3>Ciclos Formativos Recomendados</h3>
        <p class="section-description">
          Basándonos en tu perfil, estos son algunos ciclos que podrían interesarte:
        </p>
        <div class="ciclos-grid">
          {#each ciclosRecomendados as ciclo}
            <div class="ciclo-card">
              <div class="ciclo-header">
                <span class="nivel-badge">{ciclo.nivel}</span>
              </div>
              <h4>{ciclo.nombre}</h4>
              <p class="familia-tag">📚 {ciclo.familia}</p>
              <p class="centros-info">
                📍 {ciclo.centros} centros disponibles en Málaga
              </p>
              <button class="btn-ver-centros">Ver centros →</button>
            </div>
          {/each}
        </div>
      </div>

      <!-- Acciones -->
      <div class="actions">
        <button class="btn-secondary" on:click={repetirTest}>
          🔄 Repetir Test
        </button>
        <button class="btn-primary" on:click={descargarPDF}>
          📄 Descargar PDF
        </button>
      </div>

      <!-- Info adicional -->
      <div class="info-box">
        <p>
          💡 <strong>Siguiente paso:</strong> Explora los centros educativos donde se imparten 
          estos ciclos formativos en Málaga. Puedes visitarlos durante sus jornadas de puertas abiertas.
        </p>
      </div>
    </div>
  {:else}
    <div class="loading">
      <div class="spinner"></div>
      <p>Calculando resultados...</p>
    </div>
  {/if}
</div>

<style>
  .results-container {
    min-height: 100vh;
    background: linear-gradient(135deg, #E8F5E9 0%, #f5f5f5 100%);
    padding: 20px;
  }

  .results-header {
    max-width: 1000px;
    margin: 0 auto 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .back-link, .btn-link {
    color: #009639;
    text-decoration: none;
    font-weight: 500;
    background: none;
    border: none;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 1rem;
  }

  .back-link:hover, .btn-link:hover {
    text-decoration: underline;
  }

  .results-card {
    max-width: 1000px;
    margin: 0 auto;
    background: white;
    padding: 3rem;
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  }

  .congrats {
    text-align: center;
    margin-bottom: 3rem;
  }

  .emoji-container {
    margin-bottom: 1rem;
  }

  .emoji {
    font-size: 4rem;
    display: inline-block;
    animation: bounce 1s ease infinite;
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
  }

  .congrats h1 {
    color: #212121;
    font-size: 2.5rem;
    margin: 0 0 1rem 0;
    font-weight: 700;
  }

  .subtitle {
    color: #616161;
    font-size: 1.1rem;
    max-width: 600px;
    margin: 0 auto;
    line-height: 1.6;
  }

  .main-result {
    text-align: center;
    padding: 2.5rem;
    background: linear-gradient(135deg, #E8F5E9 0%, #ffffff 100%);
    border-radius: 16px;
    margin-bottom: 3rem;
    border: 2px solid #009639;
  }

  .label {
    color: #616161;
    font-size: 1rem;
    margin: 0 0 0.5rem 0;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: 600;
  }

  .familia-principal {
    color: #009639;
    font-size: 2rem;
    margin: 0 0 1.5rem 0;
    font-weight: 700;
  }

  .afinidad-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: #009639;
    color: white;
    padding: 0.75rem 2rem;
    border-radius: 25px;
    font-weight: 600;
    font-size: 1.2rem;
    box-shadow: 0 4px 12px rgba(0, 150, 57, 0.3);
    margin-bottom: 1rem;
  }

  .badge-icon {
    font-size: 1.3rem;
  }

  .descripcion {
    color: #616161;
    margin-top: 1.5rem;
    font-size: 1rem;
    line-height: 1.6;
  }

  .chart-section {
    margin: 3rem 0;
    text-align: center;
  }

  .chart-section h3 {
    color: #212121;
    font-size: 1.75rem;
    margin-bottom: 0.5rem;
  }

  .chart-description {
    color: #616161;
    margin-bottom: 2rem;
  }

  .chart-container {
    max-width: 600px;
    margin: 0 auto;
    padding: 2rem;
    background: #fafafa;
    border-radius: 16px;
  }

  .top-familias {
    margin: 3rem 0;
  }

  .top-familias h3 {
    color: #212121;
    font-size: 1.75rem;
    margin-bottom: 2rem;
    text-align: center;
  }

  .familias-list {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .familia-item {
    background: #fafafa;
    padding: 1.5rem;
    border-radius: 12px;
    animation: slideIn 0.5s ease forwards;
    opacity: 0;
  }

  @keyframes slideIn {
    from {
      opacity: 0;
      transform: translateX(-20px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }

  .familia-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .ranking-badge {
    background: #009639;
    color: white;
    width: 32px;
    height: 32px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 0.9rem;
    flex-shrink: 0;
  }

  .familia-nombre {
    color: #212121;
    font-weight: 600;
    font-size: 1.1rem;
  }

  .barra-container {
    position: relative;
    height: 36px;
    background: #e0e0e0;
    border-radius: 18px;
    overflow: hidden;
  }

  .barra-fill {
    height: 100%;
    background: linear-gradient(90deg, #009639 0%, #00B248 100%);
    animation: fillBar 1s ease forwards;
    width: 0;
    box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.1);
  }

  @keyframes fillBar {
    to {
      width: var(--width);
    }
  }

  .puntuacion {
    position: absolute;
    right: 16px;
    top: 50%;
    transform: translateY(-50%);
    color: #212121;
    font-weight: 700;
    font-size: 1rem;
    text-shadow: 0 1px 2px rgba(255, 255, 255, 0.8);
  }

  .ciclos-section {
    margin: 3rem 0;
  }

  .ciclos-section h3 {
    color: #212121;
    font-size: 1.75rem;
    margin-bottom: 0.5rem;
    text-align: center;
  }

  .section-description {
    text-align: center;
    color: #616161;
    margin-bottom: 2rem;
  }

  .ciclos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }

  .ciclo-card {
    background: #fafafa;
    padding: 1.5rem;
    border-radius: 12px;
    border: 2px solid #e0e0e0;
    transition: all 0.3s ease;
  }

  .ciclo-card:hover {
    border-color: #009639;
    transform: translateY(-4px);
    box-shadow: 0 8px 20px rgba(0, 150, 57, 0.15);
  }

  .ciclo-header {
    margin-bottom: 1rem;
  }

  .nivel-badge {
    display: inline-block;
    background: #009639;
    color: white;
    padding: 0.4rem 1rem;
    border-radius: 15px;
    font-size: 0.85rem;
    font-weight: 600;
  }

  .ciclo-card h4 {
    color: #212121;
    margin: 0.75rem 0;
    font-size: 1.2rem;
    line-height: 1.4;
  }

  .familia-tag {
    color: #616161;
    font-size: 0.9rem;
    margin: 0.5rem 0;
  }

  .centros-info {
    color: #009639;
    margin: 0.5rem 0 1rem 0;
    font-size: 0.95rem;
    font-weight: 500;
  }

  .btn-ver-centros {
    width: 100%;
    padding: 0.75rem;
    background: white;
    border: 2px solid #009639;
    color: #009639;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }

  .btn-ver-centros:hover {
    background: #009639;
    color: white;
  }

  .actions {
    display: flex;
    gap: 1rem;
    margin: 3rem 0 2rem 0;
    justify-content: center;
    flex-wrap: wrap;
  }

  .btn-primary, .btn-secondary {
    padding: 1rem 2.5rem;
    border: none;
    border-radius: 10px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 1rem;
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
  }

  .btn-primary {
    background: #009639;
    color: white;
    box-shadow: 0 4px 12px rgba(0, 150, 57, 0.3);
  }

  .btn-primary:hover {
    background: #007A33;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 150, 57, 0.4);
  }

  .btn-secondary {
    background: white;
    color: #009639;
    border: 2px solid #009639;
  }

  .btn-secondary:hover {
    background: #E8F5E9;
    transform: translateY(-2px);
  }

  .info-box {
    background: #FFF3E0;
    border-left: 4px solid #FF9800;
    padding: 1.5rem;
    border-radius: 8px;
    margin-top: 2rem;
  }

  .info-box p {
    margin: 0;
    color: #616161;
    line-height: 1.6;
  }

  .info-box strong {
    color: #212121;
  }

  .loading {
    text-align: center;
    padding: 4rem 2rem;
    background: white;
    border-radius: 16px;
    max-width: 400px;
    margin: 4rem auto;
  }

  .spinner {
    width: 50px;
    height: 50px;
    border: 4px solid #e0e0e0;
    border-top-color: #009639;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin: 0 auto 1rem;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  @media (max-width: 768px) {
    .results-card {
      padding: 2rem 1.5rem;
    }

    .congrats h1 {
      font-size: 2rem;
    }

    .familia-principal {
      font-size: 1.5rem;
    }

    .ciclos-grid {
      grid-template-columns: 1fr;
    }

    .actions {
      flex-direction: column;
    }

    .btn-primary, .btn-secondary {
      width: 100%;
    }
  }
</style>