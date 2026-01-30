<script>
  import { onMount } from 'svelte';

  let chartCanvas;
  let Chart;

  const resultados = {
    familiaPrincipal: 'Informática y Comunicaciones',
    afinidad: 95,
    top5: [
      { nombre: 'Informática y Comunicaciones', puntuacion: 95 },
      { nombre: 'Sanidad', puntuacion: 78 },
      { nombre: 'Servicios Socioculturales', puntuacion: 65 },
      { nombre: 'Electricidad y Electrónica', puntuacion: 58 },
      { nombre: 'Administración y Gestión', puntuacion: 52 }
    ],
    ciclos: [
      {
        nombre: 'Desarrollo de aplicaciones web',
        nivel: 'Grado Superior',
        centros: 12
      },
      {
        nombre: 'Sistemas microinformáticos y redes',
        nivel: 'Grado Medio',
        centros: 18
      }
    ]
  };

  onMount(async () => {
    // Importar Chart.js dinámicamente
    const ChartModule = await import('chart.js/auto');
    Chart = ChartModule.default;

    // Crear gráfico
    const ctx = chartCanvas.getContext('2d');
    new Chart(ctx, {
      type: 'radar',
      data: {
        labels: resultados.top5.map(f => f.nombre),
        datasets: [{
          label: 'Afinidad (%)',
          data: resultados.top5.map(f => f.puntuacion),
          fill: true,
          backgroundColor: 'rgba(0, 150, 57, 0.2)',
          borderColor: 'rgb(0, 150, 57)',
          pointBackgroundColor: 'rgb(0, 150, 57)',
          pointBorderColor: '#fff',
          pointHoverBackgroundColor: '#fff',
          pointHoverBorderColor: 'rgb(0, 150, 57)'
        }]
      },
      options: {
        scales: {
          r: {
            beginAtZero: true,
            max: 100
          }
        }
      }
    });
  });
</script>

<div class="results-container">
  <div class="results-header">
    <a href="/" class="back-link">← Volver al inicio</a>
  </div>

  <div class="results-card">
    <div class="congrats">
      <span class="emoji">🎉</span>
      <h1>¡Resultados de tu test!</h1>
    </div>

    <div class="main-result">
      <p class="label">Tu perfil se alinea principalmente con:</p>
      <h2 class="familia-principal">{resultados.familiaPrincipal}</h2>
      <div class="afinidad-badge">
        Afinidad: {resultados.afinidad}%
      </div>
    </div>

    <div class="chart-container">
      <canvas bind:this={chartCanvas}></canvas>
    </div>

    <div class="top-familias">
      <h3>Top 5 Familias Profesionales</h3>
      {#each resultados.top5 as familia}
        <div class="familia-item">
          <span class="familia-nombre">{familia.nombre}</span>
          <div class="barra-container">
            <div class="barra-fill" style="width: {familia.puntuacion}%"></div>
            <span class="puntuacion">{familia.puntuacion}%</span>
          </div>
        </div>
      {/each}
    </div>

    <div class="ciclos-recomendados">
      <h3>Ciclos Formativos Recomendados</h3>
      {#each resultados.ciclos as ciclo}
        <div class="ciclo-card">
          <div class="ciclo-header">
            <span class="nivel-badge">{ciclo.nivel}</span>
          </div>
          <h4>{ciclo.nombre}</h4>
          <p class="centros-info">
            📍 {ciclo.centros} centros disponibles en Málaga
          </p>
        </div>
      {/each}
    </div>

    <div class="actions">
      <a href="/test" class="btn-secondary">Repetir Test</a>
      <button class="btn-primary">Descargar PDF</button>
    </div>
  </div>
</div>

<style>
  .results-container {
    min-height: 100vh;
    background: #f5f5f5;
    padding: 20px;
  }

  .results-header {
    max-width: 900px;
    margin: 0 auto 1rem;
  }

  .back-link {
    color: #009639;
    text-decoration: none;
    font-weight: 500;
  }

  .results-card {
    max-width: 900px;
    margin: 0 auto;
    background: white;
    padding: 2.5rem;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  .congrats {
    text-align: center;
    margin-bottom: 2rem;
  }

  .emoji {
    font-size: 3rem;
    display: block;
    margin-bottom: 1rem;
  }

  .congrats h1 {
    color: #212121;
    font-size: 2rem;
    margin: 0;
  }

  .main-result {
    text-align: center;
    padding: 2rem;
    background: linear-gradient(135deg, #E8F5E9 0%, #ffffff 100%);
    border-radius: 12px;
    margin-bottom: 2rem;
  }

  .label {
    color: #616161;
    font-size: 1rem;
    margin: 0 0 0.5rem 0;
  }

  .familia-principal {
    color: #009639;
    font-size: 1.75rem;
    margin: 0 0 1rem 0;
    font-weight: 700;
  }

  .afinidad-badge {
    display: inline-block;
    background: #009639;
    color: white;
    padding: 0.5rem 1.5rem;
    border-radius: 20px;
    font-weight: 600;
    font-size: 1.1rem;
  }

  .chart-container {
    max-width: 500px;
    margin: 2rem auto;
  }

  .top-familias {
    margin: 2rem 0;
  }

  .top-familias h3 {
    color: #212121;
    margin-bottom: 1.5rem;
  }

  .familia-item {
    margin-bottom: 1.5rem;
  }

  .familia-nombre {
    display: block;
    color: #212121;
    font-weight: 500;
    margin-bottom: 0.5rem;
  }

  .barra-container {
    position: relative;
    height: 30px;
    background: #e0e0e0;
    border-radius: 15px;
    overflow: hidden;
  }

  .barra-fill {
    height: 100%;
    background: linear-gradient(90deg, #009639 0%, #00B248 100%);
    transition: width 0.5s ease;
  }

  .puntuacion {
    position: absolute;
    right: 10px;
    top: 50%;
    transform: translateY(-50%);
    color: #212121;
    font-weight: 600;
    font-size: 0.9rem;
  }

  .ciclos-recomendados {
    margin: 2rem 0;
  }

  .ciclos-recomendados h3 {
    color: #212121;
    margin-bottom: 1.5rem;
  }

  .ciclo-card {
    background: #f5f5f5;
    padding: 1.5rem;
    border-radius: 10px;
    margin-bottom: 1rem;
  }

  .ciclo-header {
    margin-bottom: 0.5rem;
  }

  .nivel-badge {
    display: inline-block;
    background: #009639;
    color: white;
    padding: 0.25rem 0.75rem;
    border-radius: 12px;
    font-size: 0.8rem;
    font-weight: 600;
  }

  .ciclo-card h4 {
    color: #212121;
    margin: 0.5rem 0;
    font-size: 1.2rem;
  }

  .centros-info {
    color: #616161;
    margin: 0;
    font-size: 0.9rem;
  }

  .actions {
    display: flex;
    gap: 1rem;
    margin-top: 2rem;
    justify-content: center;
  }

  .btn-primary, .btn-secondary {
    padding: 0.875rem 2rem;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 1rem;
    text-decoration: none;
    display: inline-block;
  }

  .btn-primary {
    background: #009639;
    color: white;
  }

  .btn-primary:hover {
    background: #007A33;
  }

  .btn-secondary {
    background: white;
    color: #009639;
    border: 2px solid #009639;
  }

  .btn-secondary:hover {
    background: #E8F5E9;
  }

  @media (max-width: 600px) {
    .results-card {
      padding: 1.5rem;
    }

    .actions {
      flex-direction: column;
    }

    .btn-primary, .btn-secondary {
      width: 100%;
    }
  }
</style>