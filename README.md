<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TDAH — Você Tem?</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #12121a;
    --card: #1a1a26;
    --border: #2a2a40;
    --accent: #ff4d6d;
    --accent2: #7c3aed;
    --accent3: #06b6d4;
    --text: #e8e8f0;
    --muted: #8888aa;
    --gold: #f59e0b;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
    cursor: default;
  }

  /* ─── NOISE OVERLAY ─── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* ─── HERO ─── */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 2rem;
    position: relative;
    overflow: hidden;
  }

  .hero-glow {
    position: absolute;
    width: 700px; height: 700px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(124,58,237,0.18) 0%, transparent 70%);
    top: 50%; left: 50%;
    transform: translate(-50%, -60%);
    pointer-events: none;
    animation: pulse 5s ease-in-out infinite;
  }
  .hero-glow2 {
    position: absolute;
    width: 400px; height: 400px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(255,77,109,0.12) 0%, transparent 70%);
    top: 60%; left: 60%;
    transform: translate(-50%,-50%);
    pointer-events: none;
    animation: pulse 7s ease-in-out infinite reverse;
  }

  @keyframes pulse {
    0%,100% { transform: translate(-50%,-60%) scale(1); opacity: 1; }
    50% { transform: translate(-50%,-60%) scale(1.1); opacity: 0.7; }
  }

  .badge {
    display: inline-block;
    border: 1px solid var(--accent);
    color: var(--accent);
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    padding: 0.35rem 1rem;
    border-radius: 999px;
    margin-bottom: 2rem;
    animation: fadeUp 0.8s ease forwards;
    opacity: 0;
    animation-delay: 0.1s;
  }

  h1 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(3rem, 8vw, 6.5rem);
    font-weight: 800;
    line-height: 1;
    letter-spacing: -0.02em;
    animation: fadeUp 0.8s ease forwards;
    opacity: 0;
    animation-delay: 0.25s;
  }

  h1 span.red { color: var(--accent); }
  h1 span.purple { color: #a78bfa; }

  .hero-sub {
    font-size: clamp(1rem, 2vw, 1.25rem);
    color: var(--muted);
    max-width: 560px;
    line-height: 1.7;
    margin-top: 1.5rem;
    font-weight: 300;
    animation: fadeUp 0.8s ease forwards;
    opacity: 0;
    animation-delay: 0.4s;
  }

  .hero-cta {
    margin-top: 2.5rem;
    animation: fadeUp 0.8s ease forwards;
    opacity: 0;
    animation-delay: 0.55s;
  }

  .btn-primary {
    background: linear-gradient(135deg, var(--accent2), var(--accent));
    color: #fff;
    border: none;
    padding: 1rem 2.5rem;
    border-radius: 999px;
    font-family: 'Syne', sans-serif;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 0 30px rgba(124,58,237,0.4);
    text-decoration: none;
  }
  .btn-primary:hover {
    transform: translateY(-2px) scale(1.02);
    box-shadow: 0 0 50px rgba(255,77,109,0.5);
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ─── SECTION TITLES ─── */
  section { padding: 6rem 2rem; max-width: 1100px; margin: 0 auto; }
  .section-label {
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent3);
    margin-bottom: 1rem;
  }
  .section-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 1rem;
  }
  .section-desc {
    color: var(--muted);
    font-size: 1.05rem;
    line-height: 1.7;
    max-width: 600px;
    font-weight: 300;
  }

  /* ─── WHAT IS TDAH ─── */
  .what-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 3rem;
  }
  @media(max-width:700px){ .what-grid { grid-template-columns: 1fr; } }

  .what-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 2rem;
    transition: border-color 0.3s, transform 0.3s;
    position: relative;
    overflow: hidden;
  }
  .what-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--accent2), var(--accent));
    opacity: 0;
    transition: opacity 0.3s;
  }
  .what-card:hover { border-color: var(--accent2); transform: translateY(-4px); }
  .what-card:hover::before { opacity: 1; }
  .what-card-icon { font-size: 2rem; margin-bottom: 1rem; }
  .what-card h3 {
    font-family: 'Syne', sans-serif;
    font-size: 1.15rem;
    font-weight: 700;
    margin-bottom: 0.6rem;
  }
  .what-card p { color: var(--muted); font-size: 0.95rem; line-height: 1.7; font-weight: 300; }

  /* ─── SYMPTOMS ─── */
  .symptoms-section {
    background: var(--surface);
    border-radius: 24px;
    padding: 4rem 3rem;
    margin: 0 auto 4rem;
    max-width: 1100px;
    border: 1px solid var(--border);
    position: relative;
    overflow: hidden;
  }
  .symptoms-section::after {
    content: '';
    position: absolute;
    bottom: -100px; right: -100px;
    width: 400px; height: 400px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(124,58,237,0.08) 0%, transparent 70%);
    pointer-events: none;
  }

  .symptoms-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    margin-top: 3rem;
  }
  @media(max-width:900px){ .symptoms-grid { grid-template-columns: repeat(2,1fr); } }
  @media(max-width:600px){ .symptoms-grid { grid-template-columns: 1fr; } }

  .symptom-item {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
    background: var(--card);
    padding: 1.25rem;
    border-radius: 12px;
    border: 1px solid var(--border);
    transition: border-color 0.2s;
  }
  .symptom-item:hover { border-color: var(--accent3); }
  .symptom-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--accent3);
    margin-top: 7px;
    flex-shrink: 0;
    box-shadow: 0 0 8px var(--accent3);
  }
  .symptom-text { font-size: 0.95rem; color: var(--text); line-height: 1.6; }

  /* ─── TYPES ─── */
  .types-row {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 1.5rem;
    margin-top: 3rem;
  }
  @media(max-width:700px){ .types-row { grid-template-columns: 1fr; } }

  .type-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 2rem;
    text-align: center;
    transition: all 0.3s;
  }
  .type-card:hover { transform: translateY(-6px); border-color: var(--accent2); }
  .type-icon { font-size: 2.5rem; margin-bottom: 1rem; }
  .type-card h3 {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    margin-bottom: 0.5rem;
  }
  .type-card p { color: var(--muted); font-size: 0.88rem; line-height: 1.6; font-weight: 300; }

  /* ─── BLUR / PAYWALL ─── */
  .paywall-wrap {
    position: relative;
    max-width: 1100px;
    margin: 0 auto 2rem;
    padding: 0 2rem;
  }

  .blurred-content {
    filter: blur(6px);
    user-select: none;
    pointer-events: none;
    padding: 2rem;
    background: var(--card);
    border-radius: 20px;
    border: 1px solid var(--border);
  }

  .blurred-content h3 {
    font-family: 'Syne', sans-serif;
    font-size: 1.4rem;
    font-weight: 700;
    margin-bottom: 1rem;
  }
  .blurred-content p { color: var(--muted); line-height: 1.7; margin-bottom: 0.8rem; }

  .paywall-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: linear-gradient(to bottom, transparent 0%, rgba(10,10,15,0.85) 40%, rgba(10,10,15,0.98) 100%);
    border-radius: 20px;
    padding: 2rem;
    text-align: center;
    z-index: 10;
  }

  .lock-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
    filter: drop-shadow(0 0 20px rgba(245,158,11,0.5));
    animation: lockBounce 2s ease-in-out infinite;
  }
  @keyframes lockBounce {
    0%,100%{ transform: translateY(0) rotate(-5deg); }
    50%{ transform: translateY(-8px) rotate(5deg); }
  }

  .paywall-title {
    font-family: 'Syne', sans-serif;
    font-size: 1.8rem;
    font-weight: 800;
    margin-bottom: 0.5rem;
  }
  .paywall-title .gold { color: var(--gold); }

  .paywall-sub { color: var(--muted); font-size: 0.95rem; margin-bottom: 2rem; max-width: 400px; }

  .price-box {
    background: linear-gradient(135deg, #1a1a2e, #16213e);
    border: 1px solid var(--gold);
    border-radius: 16px;
    padding: 1.5rem 2.5rem;
    margin-bottom: 1.5rem;
    box-shadow: 0 0 30px rgba(245,158,11,0.15);
  }
  .price-box .price-label { font-size: 0.75rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--muted); }
  .price-box .price-value {
    font-family: 'Syne', sans-serif;
    font-size: 3rem;
    font-weight: 800;
    color: var(--gold);
    line-height: 1;
    margin: 0.25rem 0;
  }
  .price-box .price-desc { font-size: 0.85rem; color: var(--muted); }

  .features-list {
    list-style: none;
    text-align: left;
    margin-bottom: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }
  .features-list li { font-size: 0.9rem; color: var(--text); display: flex; align-items: center; gap: 0.5rem; }
  .features-list li::before { content: '✓'; color: var(--gold); font-weight: bold; }

  .btn-gold {
    background: linear-gradient(135deg, #f59e0b, #d97706);
    color: #0a0a0f;
    border: none;
    padding: 1rem 2.5rem;
    border-radius: 999px;
    font-family: 'Syne', sans-serif;
    font-size: 1rem;
    font-weight: 800;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 0 30px rgba(245,158,11,0.4);
    letter-spacing: 0.02em;
  }
  .btn-gold:hover { transform: scale(1.04); box-shadow: 0 0 50px rgba(245,158,11,0.6); }

  .secure-note { font-size: 0.78rem; color: var(--muted); margin-top: 0.75rem; }

  /* ─── DISCLAIMER ─── */
  .disclaimer {
    max-width: 1100px;
    margin: 0 auto 4rem;
    padding: 1.5rem 2rem;
    background: rgba(255,77,109,0.06);
    border: 1px solid rgba(255,77,109,0.2);
    border-radius: 12px;
    font-size: 0.85rem;
    color: var(--muted);
    line-height: 1.6;
    text-align: center;
  }
  .disclaimer strong { color: var(--accent); }

  /* ─── FOOTER ─── */
  footer {
    text-align: center;
    padding: 3rem 2rem;
    border-top: 1px solid var(--border);
    color: var(--muted);
    font-size: 0.85rem;
  }

  /* ─── MODAL ─── */
  .modal-bg {
    display: none;
    position: fixed; inset: 0;
    background: rgba(0,0,0,0.85);
    z-index: 10000;
    align-items: center;
    justify-content: center;
    backdrop-filter: blur(4px);
  }
  .modal-bg.open { display: flex; }
  .modal {
    background: var(--card);
    border: 1px solid var(--gold);
    border-radius: 24px;
    padding: 3rem;
    max-width: 440px;
    width: 90%;
    text-align: center;
    position: relative;
    animation: modalIn 0.35s cubic-bezier(.16,1,.3,1);
  }
  @keyframes modalIn {
    from { opacity: 0; transform: scale(0.85) translateY(20px); }
    to { opacity: 1; transform: scale(1) translateY(0); }
  }
  .modal-close {
    position: absolute; top: 1rem; right: 1.25rem;
    background: none; border: none;
    color: var(--muted); font-size: 1.5rem;
    cursor: pointer; transition: color 0.2s;
  }
  .modal-close:hover { color: var(--text); }
  .modal h2 {
    font-family: 'Syne', sans-serif;
    font-size: 1.5rem; font-weight: 800;
    margin-bottom: 0.5rem;
  }
  .modal p { color: var(--muted); font-size: 0.9rem; line-height: 1.6; margin-bottom: 1.5rem; }
  .modal input {
    width: 100%;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 0.85rem 1rem;
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.95rem;
    margin-bottom: 1rem;
    outline: none;
    transition: border-color 0.2s;
  }
  .modal input:focus { border-color: var(--gold); }
  .modal-joke {
    display: none;
    padding: 1.5rem;
    background: rgba(245,158,11,0.06);
    border: 1px solid rgba(245,158,11,0.2);
    border-radius: 12px;
    color: var(--text);
    font-size: 0.95rem;
    line-height: 1.7;
    margin-top: 1rem;
  }
  .modal-joke .joke-emoji { font-size: 2.5rem; margin-bottom: 0.75rem; }
  .modal-joke strong { color: var(--gold); }

  /* divider */
  hr.divider { border: none; border-top: 1px solid var(--border); margin: 4rem 2rem; }
</style>
</head>
<body>

<!-- HERO -->
<div class="hero">
  <div class="hero-glow"></div>
  <div class="hero-glow2"></div>
  <div class="badge">Saúde Mental · TDAH</div>
  <h1>Você tem <span class="red">TDAH</span>?<br><span class="purple">Descubra agora.</span></h1>
  <p class="hero-sub">
    Milhões de brasileiros vivem com TDAH sem saber. Entenda os sintomas, os tipos e, com um simples pagamento, descubra se você é um deles.
  </p>
  <div class="hero-cta">
    <a href="#sintomas" class="btn-primary">Conhecer os Sintomas</a>
  </div>
</div>

<!-- O QUE É TDAH -->
<section id="oq">
  <p class="section-label">Entenda o transtorno</p>
  <h2 class="section-title">O que é o TDAH?</h2>
  <p class="section-desc">
    O Transtorno do Déficit de Atenção com Hiperatividade é um transtorno neurobiológico que afeta crianças e adultos, comprometendo atenção, controle de impulsos e, em alguns casos, nível de atividade.
  </p>

  <div class="what-grid">
    <div class="what-card">
      <div class="what-card-icon">🧠</div>
      <h3>Base Neurológica</h3>
      <p>O TDAH é causado por diferenças no funcionamento dos neurotransmissores dopamina e noradrenalina no cérebro, especialmente nas regiões de controle executivo.</p>
    </div>
    <div class="what-card">
      <div class="what-card-icon">🧬</div>
      <h3>Componente Genético</h3>
      <p>Tem forte hereditariedade — cerca de 70 a 80% dos casos têm base genética. Se um familiar próximo tem, a chance de você também ter é significativamente maior.</p>
    </div>
    <div class="what-card">
      <div class="what-card-icon">📊</div>
      <h3>Prevalência</h3>
      <p>Afeta aproximadamente 5% das crianças e 2,5% dos adultos em todo o mundo. No Brasil, estima-se mais de 2 milhões de adultos com diagnóstico ainda não realizado.</p>
    </div>
    <div class="what-card">
      <div class="what-card-icon">⏳</div>
      <h3>Não Tem Cura, Mas Tem Tratamento</h3>
      <p>Com o diagnóstico correto, o TDAH é tratável com terapia cognitivo-comportamental, medicação e mudanças de estilo de vida — o que transforma completamente a qualidade de vida.</p>
    </div>
  </div>
</section>

<!-- SINTOMAS -->
<div class="symptoms-section" id="sintomas">
  <p class="section-label">Os principais sinais</p>
  <h2 class="section-title">Sintomas mais comuns</h2>
  <p class="section-desc">
    Os sintomas variam entre desatenção, hiperatividade e impulsividade. Veja abaixo os mais frequentes relatados por pessoas diagnosticadas.
  </p>

  <div class="symptoms-grid">
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Dificuldade em manter atenção em tarefas longas ou pouco estimulantes</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Esquecimentos frequentes de compromissos, objetos e tarefas do dia a dia</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Inquietação física, dificuldade de ficar parado por muito tempo</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Impulsividade nas falas e decisões — falar antes de pensar</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Procrastinação crônica mesmo em tarefas importantes</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Hiperfoco em atividades de grande interesse e negligência em outras</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Desorganização constante com espaços, arquivos e tempo</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Sensibilidade emocional intensa e dificuldade de regular emoções</span></div>
    <div class="symptom-item"><div class="symptom-dot"></div><span class="symptom-text">Dificuldade em iniciar tarefas, mesmo quando se quer fazê-las</span></div>
  </div>
</div>

<!-- TIPOS -->
<section id="tipos">
  <p class="section-label">Classificações do DSM-5</p>
  <h2 class="section-title">Os 3 tipos de TDAH</h2>
  <p class="section-desc">
    O diagnóstico do TDAH é dividido em três apresentações clínicas diferentes, conforme o Manual Diagnóstico e Estatístico de Transtornos Mentais.
  </p>
  <div class="types-row">
    <div class="type-card">
      <div class="type-icon">🌀</div>
      <h3>Predominantemente Desatento</h3>
      <p>Dificuldade de foco, organização e conclusão de tarefas. Muito comum em adultos, especialmente mulheres — frequentemente passa despercebido.</p>
    </div>
    <div class="type-card">
      <div class="type-icon">⚡</div>
      <h3>Predominantemente Hiperativo-Impulsivo</h3>
      <p>Agitação motora, dificuldade de esperar, fala excessiva. Mais prevalente em crianças do sexo masculino. Costuma ser o primeiro a ser diagnosticado.</p>
    </div>
    <div class="type-card">
      <div class="type-icon">🔄</div>
      <h3>Combinado</h3>
      <p>Apresenta sintomas tanto de desatenção quanto de hiperatividade/impulsividade. É o tipo mais comum na população geral.</p>
    </div>
  </div>
</section>

<hr class="divider">

<!-- PAYWALL -->
<div class="paywall-wrap">
  <div class="blurred-content" aria-hidden="true">
    <h3>Resultado da sua análise de sintomas</h3>
    <p>Com base nos padrões clínicos do DSM-5, sua combinação de sintomas apresenta uma correlação significativa com o subtipo predominantemente desatento do TDAH. A frequência e intensidade relatadas dos seus padrões de comportamento estão alinhadas com...</p>
    <p>Indivíduos com este perfil geralmente apresentam dificuldades em ambientes de alta demanda cognitiva, como o trabalho e os estudos, mas respondem muito bem ao tratamento combinado de...</p>
    <p>Nossa análise indica que você deve buscar avaliação com um psiquiatra ou neurologista especializado em TDAH adulto, com foco especial em...</p>
    <p>✅ Probabilidade estimada: alta. ✅ Tipo provável: combinado. ✅ Recomendações personalizadas disponíveis abaixo...</p>
  </div>

  <div class="paywall-overlay">
    <div class="lock-icon">🔒</div>
    <h2 class="paywall-title">Desbloqueie seu <span class="gold">Resultado</span></h2>
    <p class="paywall-sub">Seu diagnóstico personalizado está pronto — mas só você pode desblloqueá-lo. Por apenas um pagamento único você acessa sua análise completa.</p>

    <div class="price-box">
      <div class="price-label">Acesso único e # Voc-tem-TDAH-
Você tem TDAH vamos descobrir juntos
