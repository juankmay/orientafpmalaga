<script>
  let currentQuestion = 0;
  let selectedOption = null;

  const questions = [
    {
      id: 1,
      text: '¿Qué tipo de actividades te resultan más atractivas?',
      options: [
        'Trabajar con ordenadores y programar',
        'Cuidar y ayudar a personas',
        'Crear contenidos artísticos',
        'Trabajar con máquinas y vehículos'
      ]
    },
    {
      id: 2,
      text: '¿En qué entorno te sentirías más cómodo?',
      options: [
        'En una oficina',
        'Al aire libre',
        'En un taller o laboratorio',
        'Con clientes y público'
      ]
    },
    {
      id: 3,
      text: '¿Qué asignatura te gusta más?',
      options: [
        'Matemáticas o Tecnología',
        'Biología o Química',
        'Lengua o Idiomas',
        'Educación Física o Plástica'
      ]
    }
  ];

  function selectOption(index) {
    selectedOption = index;
  }

  function nextQuestion() {
    if (selectedOption === null) {
      alert('Por favor selecciona una opción');
      return;
    }
    
    if (currentQuestion < questions.length - 1) {
      currentQuestion++;
      selectedOption = null;
    } else {
      // Ir a resultados
      window.location.href = '/resultados';
    }
  }

  function previousQuestion() {
    if (currentQuestion > 0) {
      currentQuestion--;
      selectedOption = null;
    }
  }

  $: progress = Math.round(((currentQuestion + 1) / questions.length) * 100);
</script>

<div class="test-container">
  <div class="test-header">
    <a href="/" class="back-link">← Volver al inicio</a>
    <div class="progress-info">
      Pregunta {currentQuestion + 1} de {questions.length}
    </div>
  </div>

  <div class="progress-bar">
    <div class="progress-fill" style="width: {progress}%"></div>
  </div>

  <div class="question-card">
    <h2 class="question-text">
      {questions[currentQuestion].text}
    </h2>

    <div class="options">
      {#each questions[currentQuestion].options as option, index}
        <button
          class="option-button"
          class:selected={selectedOption === index}
          on:click={() => selectOption(index)}
        >
          <span class="option-indicator">
            {selectedOption === index ? '●' : '○'}
          </span>
          <span class="option-text">{option}</span>
        </button>
      {/each}
    </div>

    <div class="navigation">
      {#if currentQuestion > 0}
        <button class="btn-secondary" on:click={previousQuestion}>
          ← Anterior
        </button>
      {/if}
      
      <button class="btn-primary" on:click={nextQuestion}>
        {currentQuestion === questions.length - 1 ? 'Ver Resultados' : 'Siguiente →'}
      </button>
    </div>
  </div>
</div>

<style>
  .test-container {
    min-height: 100vh;
    background: #f5f5f5;
    padding: 20px;
  }

  .test-header {
    max-width: 800px;
    margin: 0 auto 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .back-link {
    color: #009639;
    text-decoration: none;
    font-weight: 500;
  }

  .back-link:hover {
    text-decoration: underline;
  }

  .progress-info {
    color: #616161;
    font-size: 0.9rem;
  }

  .progress-bar {
    max-width: 800px;
    margin: 0 auto 2rem;
    height: 8px;
    background: #e0e0e0;
    border-radius: 4px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: #009639;
    transition: width 0.3s ease;
  }

  .question-card {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    padding: 2.5rem;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  .question-text {
    font-size: 1.5rem;
    color: #212121;
    margin: 0 0 2rem 0;
    line-height: 1.4;
  }

  .options {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 2rem;
  }

  .option-button {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1.25rem 1.5rem;
    background: white;
    border: 2px solid #e0e0e0;
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.2s ease;
    text-align: left;
    width: 100%;
    font-size: 1rem;
  }

  .option-button:hover {
    border-color: #009639;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 150, 57, 0.2);
  }

  .option-button.selected {
    border-color: #009639;
    background: #E8F5E9;
  }

  .option-indicator {
    font-size: 1.5rem;
    color: #009639;
    flex-shrink: 0;
  }

  .option-text {
    flex: 1;
    color: #212121;
  }

  .navigation {
    display: flex;
    gap: 1rem;
    justify-content: flex-end;
  }

  .btn-primary, .btn-secondary {
    padding: 0.875rem 2rem;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 1rem;
  }

  .btn-primary {
    background: #009639;
    color: white;
  }

  .btn-primary:hover {
    background: #007A33;
    transform: translateY(-2px);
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
    .question-card {
      padding: 1.5rem;
    }

    .question-text {
      font-size: 1.25rem;
    }

    .navigation {
      flex-direction: column;
    }

    .btn-primary, .btn-secondary {
      width: 100%;
    }
  }
</style>