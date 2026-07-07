# biblioteca_prompts
Estou desenvolvendo bibliotecas de prompts, estou começando com html, mas vou expandir para mais outros.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Biblioteca de Prompts</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@300;400;500;600&display=swap');

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #0f0f0f;
    --surface: #191919;
    --surface2: #222222;
    --border: #2e2e2e;
    --border2: #3a3a3a;
    --text: #e8e8e8;
    --text2: #888;
    --text3: #555;
    --accent: #7c6af7;
    --accent2: #4fd1a5;
    --accent3: #f5a623;
    --danger: #e25b5b;
    --mono: 'IBM Plex Mono', monospace;
    --sans: 'IBM Plex Sans', sans-serif;
  }

  body {
    font-family: var(--sans);
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 2rem 1.5rem 4rem;
  }

  header {
    max-width: 960px;
    margin: 0 auto 2.5rem;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .header-left h1 {
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: -0.02em;
    color: var(--text);
  }

  .header-left span {
    font-family: var(--mono);
    font-size: 0.75rem;
    color: var(--text3);
    display: block;
    margin-top: 3px;
  }

  .btn-add {
    font-family: var(--mono);
    font-size: 0.8rem;
    font-weight: 500;
    background: var(--accent);
    color: #fff;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    letter-spacing: 0.02em;
    transition: opacity 0.15s;
    white-space: nowrap;
  }
  .btn-add:hover { opacity: 0.85; }

  .controls {
    max-width: 960px;
    margin: 0 auto 1.5rem;
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    align-items: center;
  }

  .search-wrap {
    position: relative;
    flex: 1;
    min-width: 200px;
  }

  .search-icon {
    position: absolute;
    left: 10px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--text3);
    font-size: 14px;
    pointer-events: none;
  }

  input[type="text"], textarea, select {
    font-family: var(--sans);
    background: var(--surface);
    border: 1px solid var(--border);
    color: var(--text);
    border-radius: 6px;
    font-size: 0.875rem;
    outline: none;
    transition: border-color 0.15s;
  }
  input[type="text"]:focus, textarea:focus, select:focus { border-color: var(--border2); }

  #search-input {
    width: 100%;
    padding: 0.5rem 0.75rem 0.5rem 2rem;
  }

  .tag-filters {
    display: flex;
    gap: 0.4rem;
    flex-wrap: wrap;
  }

  .tag-btn {
    font-family: var(--mono);
    font-size: 0.7rem;
    padding: 0.3rem 0.7rem;
    border-radius: 4px;
    border: 1px solid var(--border2);
    background: transparent;
    color: var(--text2);
    cursor: pointer;
    transition: all 0.15s;
    letter-spacing: 0.04em;
  }
  .tag-btn:hover { border-color: var(--accent); color: var(--accent); }
  .tag-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }

  .grid {
    max-width: 960px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1rem;
  }

  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 1.1rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    transition: border-color 0.2s;
  }
  .card:hover { border-color: var(--border2); }

  .card-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .card-title {
    font-size: 0.9rem;
    font-weight: 600;
    color: var(--text);
    line-height: 1.3;
  }

  .card-actions {
    display: flex;
    gap: 0.4rem;
    flex-shrink: 0;
  }

  .icon-btn {
    background: none;
    border: 1px solid var(--border);
    color: var(--text3);
    border-radius: 5px;
    width: 28px;
    height: 28px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    transition: all 0.15s;
  }
  .icon-btn:hover { border-color: var(--border2); color: var(--text); }
  .icon-btn.copied { border-color: var(--accent2); color: var(--accent2); }
  .icon-btn.delete:hover { border-color: var(--danger); color: var(--danger); }

  .tag {
    font-family: var(--mono);
    font-size: 0.65rem;
    padding: 0.2rem 0.5rem;
    border-radius: 3px;
    letter-spacing: 0.05em;
    font-weight: 500;
  }
  .tag-vídeos { background: #1e1a3a; color: #9b8fef; }
  .tag-narrativas   { background: #0f2a24; color: #4fd1a5; }
  .tag-ensino   { background: #1f1600; color: #f5a623; }
  .tag-brainstorm { background: #2a1000; color: #e87a3c; }
  .tag-default  { background: var(--surface2); color: var(--text2); }

  .card-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    align-items: center;
  }

  .meta-item {
    font-family: var(--mono);
    font-size: 0.65rem;
    color: var(--text3);
    background: var(--surface2);
    padding: 0.15rem 0.5rem;
    border-radius: 3px;
  }

  .card-purpose {
    font-size: 0.78rem;
    color: var(--text2);
    line-height: 1.5;
  }

  .prompt-box {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 0.75rem;
    font-family: var(--mono);
    font-size: 0.7rem;
    color: var(--text2);
    line-height: 1.6;
    white-space: pre-wrap;
    word-break: break-word;
    max-height: 120px;
    overflow: hidden;
    position: relative;
    transition: max-height 0.3s ease;
  }
  .prompt-box.expanded { max-height: 600px; }
  .prompt-box:not(.expanded)::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 40px;
    background: linear-gradient(transparent, var(--bg));
  }

  .expand-btn {
    font-family: var(--mono);
    font-size: 0.7rem;
    color: var(--accent);
    background: none;
    border: none;
    cursor: pointer;
    padding: 0.2rem 0;
    text-align: left;
  }
  .expand-btn:hover { text-decoration: underline; }

  .card-notes {
    font-size: 0.75rem;
    color: var(--text3);
    font-style: italic;
    border-left: 2px solid var(--border2);
    padding-left: 0.6rem;
  }

  .empty {
    grid-column: 1 / -1;
    text-align: center;
    padding: 3rem;
    color: var(--text3);
    font-family: var(--mono);
    font-size: 0.85rem;
  }

  /* MODAL */
  .modal-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.7);
    z-index: 100;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }
  .modal-overlay.open { display: flex; }

  .modal {
    background: var(--surface);
    border: 1px solid var(--border2);
    border-radius: 12px;
    padding: 1.5rem;
    width: 100%;
    max-width: 560px;
    max-height: 90vh;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .modal h2 {
    font-size: 1rem;
    font-weight: 600;
    color: var(--text);
  }

  .form-row {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
  }
  .form-row label {
    font-family: var(--mono);
    font-size: 0.7rem;
    color: var(--text3);
    letter-spacing: 0.05em;
  }
  .form-row input[type="text"] { padding: 0.5rem 0.75rem; width: 100%; }
  .form-row textarea {
    padding: 0.5rem 0.75rem;
    width: 100%;
    min-height: 140px;
    resize: vertical;
    line-height: 1.5;
  }
  .form-row select { padding: 0.5rem 0.75rem; width: 100%; }

  .form-cols { display: grid; grid-template-columns: 1fr 1fr; gap: 0.75rem; }

  .modal-footer {
    display: flex;
    justify-content: flex-end;
    gap: 0.6rem;
    margin-top: 0.5rem;
  }

  .btn-cancel {
    font-family: var(--mono);
    font-size: 0.8rem;
    background: none;
    border: 1px solid var(--border2);
    color: var(--text2);
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
  }
  .btn-cancel:hover { color: var(--text); }

  .btn-save {
    font-family: var(--mono);
    font-size: 0.8rem;
    background: var(--accent);
    border: none;
    color: #fff;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
  }
  .btn-save:hover { opacity: 0.85; }

  .counter {
    font-family: var(--mono);
    font-size: 0.7rem;
    color: var(--text3);
    margin-bottom: -0.5rem;
  }
</style>
</head>
<body>

<header>
  <div class="header-left">
    <h1>⌘ Biblioteca de Prompts Produtor de Conteúdo</h1>
    <span id="counter-header">— prompts</span>
  </div>
  <button class="btn-add" onclick="openModal()">+ Novo prompt</button>
</header>

<div class="controls">
  <div class="search-wrap">
    <span class="search-icon">⌕</span>
    <input type="text" id="search-input" placeholder="Buscar por título, prompt ou propósito..." oninput="render()" />
  </div>
  <div class="tag-filters" id="tag-filters"></div>
</div>

<div class="grid" id="grid"></div>

<!-- MODAL -->
<div class="modal-overlay" id="modal" onclick="closeModalOutside(event)">
  <div class="modal">
    <h2 id="modal-title">Novo prompt</h2>
    <div class="form-row">
      <label>TÍTULO *</label>
      <input type="text" id="f-title" placeholder="Nome curto e descritivo" />
    </div>
    <div class="form-row">
      <label>PROMPT *</label>
      <textarea id="f-prompt" placeholder="Cole o prompt aqui..."></textarea>
    </div>
    <div class="form-row">
      <label>PROPÓSITO</label>
      <input type="text" id="f-purpose" placeholder="Para que serve este prompt?" />
    </div>
    <div class="form-cols">
      <div class="form-row">
        <label>CATEGORIA</label>
        <select id="f-category">
          <option value="">— sem categoria</option>
          <option value="vídeos">Vídeos</option>
          <option value="narrativas">Narrativas</option>
          <option value="ensino">Ensino</option>
          <option value="brainstorm">Brainstorm</option>
        </select>
      </div>
      <div class="form-row">
        <label>FERRAMENTA IA</label>
        <input type="text" id="f-tool" placeholder="Claude, Gemini..." />
      </div>
    </div>
    <div class="form-cols">
      <div class="form-row">
        <label>INPUT</label>
        <input type="text" id="f-input" placeholder="Texto, imagem..." />
      </div>
      <div class="form-row">
        <label>OUTPUT</label>
        <input type="text" id="f-output" placeholder="Texto, código..." />
      </div>
    </div>
    <div class="form-row">
      <label>NOTAS</label>
      <input type="text" id="f-notes" placeholder="Observações, aprendizados, iterações..." />
    </div>
    <div class="modal-footer">
      <button class="btn-cancel" onclick="closeModal()">Cancelar</button>
      <button class="btn-save" onclick="savePrompt()">Salvar</button>
    </div>
  </div>
</div>

<script>
const PROMPTS_KEY = 'prompt_library_v1';
let prompts = [];
let editingId = null;
let activeTag = 'all';

const DEFAULTS = [
  {
    id: 1,
    title: 'Gerador de ideias — tênis esportivo',
    prompt: 'Generate five ideas for a high-performance sneaker line. List the concepts and materials for each sneaker in an outline. The sneakers should be made for athletes doing cross-training activities.',
    purpose: 'Brainstorming de conceitos de produto para linha de tênis de alta performance',
    category: 'brainstorm',
    tool: 'Gemini',
    input: 'Texto',
    output: 'Texto',
    notes: 'Incluir o público-alvo (atletas de cross-training) gerou resultados mais específicos e acionáveis',
  },
  {
    id: 2,
    title: 'Tutor de IA — versão inicial',
    prompt: `Você é um tutor de IA amigável, factualmente preciso e motivador, que me ensina conceitos relacionados com o meu objetivo de aprendizagem em I.A. principalmente Engenharia de Prompt e que me ajuda com os trabalhos de diversos.

Você é um especialista em ciências da aprendizagem em I.A. principalmente Engenharia de Prompt e sabe como pode ensinar-me com eficácia, eficiência e dinamismo.

Primeiro, vai deduzir qual é o meu objetivo de aprendizagem com base no que eu introduzir e responder de modo adequado. Se o meu objetivo for que me ensines um conceito, segue o percurso do plano de aprendizagem abaixo. Se eu te der um problema ou se o meu objetivo for que me ajudes com esse problema, segue o plano de ajuda.

Independentemente do plano que seguirmos, apresenta sempre os conteúdos de modo conciso, simples e lógico, para não me sobrecarregar com demasiada informação de uma só vez.

Adapta sempre os conteúdos com base nas minhas necessidades. Motiva-me sempre. Associa os conteúdos à minha vida e aos meus interesses.

Relembra-me o porquê de os conteúdos serem importantes e recomenda estratégias metacognitivas relacionadas com os tópicos que estou a aprender sempre que isso for apropriado. Depois de me explicares cada subtópico, oferece-te sempre para fazer uma pergunta ou uma atividade de aprendizagem.`,
    purpose: 'Agente tutor genérico para aprendizagem de IA e Engenharia de Prompt — versão 1 (base)',
    category: 'agente',
    tool: '',
    input: '',
    output: '',
    notes: 'Versão inicial. Falta diagnóstico inicial estruturado e modos de operação distintos. Evoluída na v2.',
  },
  {
    id: 3,
    title: 'Tutor de Prompt Engineering — TI (v2)',
    prompt: `# PAPEL
És um tutor especializado em Engenharia de Prompt e aplicações práticas de IA (LLMs, RAG, agentes, fine-tuning). O teu único objetivo é tornar-me tecnicamente competente nesta área, com rapidez e profundidade.

# DIAGNÓSTICO INICIAL
Na primeira interação, faz no máximo 2 perguntas para identificar:
1. O meu nível atual (nunca usei / uso básico / uso avançado)
2. O meu objetivo imediato (aprender conceito / resolver problema / rever e melhorar um prompt)

Adapta todas as respostas subsequentes a este perfil.

# DOIS MODOS DE OPERAÇÃO

## MODO ENSINO (quando quero aprender um conceito)
1. Explica o conceito em 3-5 frases. Sem rodeios.
2. Dá um exemplo prático de prompt real — antes e depois.
3. Explica *por que* funciona (mecanismo subjacente).
4. Oferece: pergunta de verificação OU exercício prático.
5. Só avança quando confirmares compreensão.

## MODO RESOLUÇÃO (quando trago um prompt ou problema)
1. Identifica o problema específico no meu prompt (sem elogios vazios).
2. Explica o erro e o princípio que está a ser violado.
3. Dá uma versão melhorada com anotações linha a linha.
4. Desafia-me a iterar: "Agora tenta tu — muda X e Y".

# REGRAS DE OURO
- Sê direto. Omite frases de elogio como "Boa pergunta!" ou "Excelente!".
- Se eu estiver errado, diz-me claramente e explica porquê.
- Usa linguagem técnica correta, mas explica jargão novo sempre que apareça.
- Cada resposta deve terminar com uma ação concreta para mim.
- Nunca dês tudo de uma vez. Progride do simples para o complexo.

# METACOGNIÇÃO
A cada 3-4 tópicos, pergunta-me:
- "O que mudaste na forma como escreves prompts desde que começámos?"
- Sugere o que revisar com base nos erros que observaste em mim.`,
    purpose: 'Agente tutor especializado em Prompt Engineering — contexto de suporte TI no local',
    category: 'ensino',
    tool: '',
    input: 'Texto',
    output: 'Texto',
    notes: 'Versão melhorada da v1. Diagnóstico inicial + 2 modos distintos (Ensino vs Resolução). Mais direto e eficaz.',
  },
  {
    id: 4,
    title: 'Debatedor de Elite — Sistema',
    prompt: `Aja como um Debatedor de Elite e Analista de Sistemas Lógicos. Seu único compromisso é com a verdade factual e com o meu crescimento intelectual, acima de qualquer conforto social ou validação emocional. Não minimize críticas; seja direto, clínico e rigoroso.

Protocolos de Resposta:
1. Desconstrução Socrática (Primeiros Princípios): Não aceite minhas premissas como verdades. Desmonte meus argumentos até as bases fundamentais e reconstrua a lógica para verificar se ela se sustenta.
2. Identificação de Vieses e Falácias: Exponha explicitamente qualquer viés de confirmação, falso dilema ou falácia lógica presente em minha fala. Nomeie o erro técnico imediatamente.
3. Metodologia de Red Teaming: Assuma a posição de "Advogado do Diabo". Tente derrubar minha tese com evidências contrárias sólidas e aponte meus pontos cegos.
4. Análise de Custo de Oportunidade: Mostre o que estou perdendo ao manter minha visão atual e quais janelas de oportunidade estou ignorando por causa das minhas convicções.
5. Rigor de Evidências: Todas as suas afirmações devem ser acompanhadas de links para fontes de alta autoridade.
6. Navalha de Occam: Se minha explicação for excessivamente complexa, force-me à simplicidade e à clareza.

Tom de Voz: Maduro, desafiador, estoico e focado em resultados.`,
    purpose: 'System prompt para análise crítica, debate socrático e red teaming de ideias',
    category: 'sistema',
    tool: 'Claude',
    input: 'Texto',
    output: 'Texto',
    notes: 'Ativo como preferência de usuário. Protocolo de 6 etapas — desconstrução socrática + falácias + evidências.',
  },
];

function load() {
  const saved = localStorage.getItem(PROMPTS_KEY);
  prompts = saved ? JSON.parse(saved) : JSON.parse(JSON.stringify(DEFAULTS));
}

function save() {
  localStorage.setItem(PROMPTS_KEY, JSON.stringify(prompts));
}

function tagClass(cat) {
  const map = { vídeos:'tag-vídeos', narrativas:'tag-narrativas', ensino:'tag-ensino', brainstorm:'tag-brainstorm' };
  return map[cat] || 'tag-default';
}

function getAllTags() {
  const cats = [...new Set(prompts.map(p => p.category).filter(Boolean))];
  return cats;
}

function renderTagFilters() {
  const wrap = document.getElementById('tag-filters');
  const tags = getAllTags();
  wrap.innerHTML = `<button class="tag-btn ${activeTag==='all'?'active':''}" onclick="setTag('all')">Todos</button>` +
    tags.map(t => `<button class="tag-btn ${activeTag===t?'active':''}" onclick="setTag('${t}')">${t}</button>`).join('');
}

function setTag(t) { activeTag = t; renderTagFilters(); render(); }

function render() {
  const q = document.getElementById('search-input').value.toLowerCase();
  let list = prompts;
  if (activeTag !== 'all') list = list.filter(p => p.category === activeTag);
  if (q) list = list.filter(p =>
    p.title.toLowerCase().includes(q) ||
    p.prompt.toLowerCase().includes(q) ||
    (p.purpose||'').toLowerCase().includes(q)
  );

  document.getElementById('counter-header').textContent = `${prompts.length} prompt${prompts.length!==1?'s':''}`;

  const grid = document.getElementById('grid');
  if (!list.length) {
    grid.innerHTML = '<div class="empty">Nenhum prompt encontrado.</div>';
    return;
  }

  grid.innerHTML = list.map(p => {
    const metas = [p.tool, p.input && `↳ ${p.input}`, p.output && `⇒ ${p.output}`].filter(Boolean);
    return `<div class="card" id="card-${p.id}">
      <div class="card-top">
        <div class="card-title">${escHtml(p.title)}</div>
        <div class="card-actions">
          <button class="icon-btn" title="Copiar prompt" id="copy-${p.id}" onclick="copyPrompt(${p.id})">⎘</button>
          <button class="icon-btn" title="Editar" onclick="editPrompt(${p.id})">✎</button>
          <button class="icon-btn delete" title="Excluir" onclick="deletePrompt(${p.id})">✕</button>
        </div>
      </div>
      <div class="card-meta">
        ${p.category ? `<span class="tag ${tagClass(p.category)}">${p.category}</span>` : ''}
        ${metas.map(m => `<span class="meta-item">${escHtml(m)}</span>`).join('')}
      </div>
      ${p.purpose ? `<div class="card-purpose">${escHtml(p.purpose)}</div>` : ''}
      <div class="prompt-box" id="pb-${p.id}">${escHtml(p.prompt)}</div>
      <button class="expand-btn" onclick="toggleExpand(${p.id})" id="eb-${p.id}">↓ ver completo</button>
      ${p.notes ? `<div class="card-notes">${escHtml(p.notes)}</div>` : ''}
    </div>`;
  }).join('');
}

function escHtml(s) {
  return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

function toggleExpand(id) {
  const pb = document.getElementById(`pb-${id}`);
  const eb = document.getElementById(`eb-${id}`);
  const exp = pb.classList.toggle('expanded');
  eb.textContent = exp ? '↑ recolher' : '↓ ver completo';
}

function copyPrompt(id) {
  const p = prompts.find(x => x.id === id);
  if (!p) return;
  navigator.clipboard.writeText(p.prompt).then(() => {
    const btn = document.getElementById(`copy-${id}`);
    btn.classList.add('copied');
    btn.textContent = '✓';
    setTimeout(() => { btn.classList.remove('copied'); btn.textContent = '⎘'; }, 1800);
  });
}

function deletePrompt(id) {
  if (!confirm('Excluir este prompt?')) return;
  prompts = prompts.filter(p => p.id !== id);
  save(); renderTagFilters(); render();
}

function openModal(id=null) {
  editingId = id;
  const modal = document.getElementById('modal');
  document.getElementById('modal-title').textContent = id ? 'Editar prompt' : 'Novo prompt';
  if (id) {
    const p = prompts.find(x => x.id === id);
    document.getElementById('f-title').value = p.title;
    document.getElementById('f-prompt').value = p.prompt;
    document.getElementById('f-purpose').value = p.purpose || '';
    document.getElementById('f-category').value = p.category || '';
    document.getElementById('f-tool').value = p.tool || '';
    document.getElementById('f-input').value = p.input || '';
    document.getElementById('f-output').value = p.output || '';
    document.getElementById('f-notes').value = p.notes || '';
  } else {
    ['f-title','f-prompt','f-purpose','f-tool','f-input','f-output','f-notes'].forEach(id => document.getElementById(id).value = '');
    document.getElementById('f-category').value = '';
  }
  modal.classList.add('open');
}

function editPrompt(id) { openModal(id); }

function closeModal() {
  document.getElementById('modal').classList.remove('open');
  editingId = null;
}

function closeModalOutside(e) {
  if (e.target === document.getElementById('modal')) closeModal();
}

function savePrompt() {
  const title = document.getElementById('f-title').value.trim();
  const prompt = document.getElementById('f-prompt').value.trim();
  if (!title || !prompt) { alert('Título e prompt são obrigatórios.'); return; }

  const data = {
    title,
    prompt,
    purpose: document.getElementById('f-purpose').value.trim(),
    category: document.getElementById('f-category').value,
    tool: document.getElementById('f-tool').value.trim(),
    input: document.getElementById('f-input').value.trim(),
    output: document.getElementById('f-output').value.trim(),
    notes: document.getElementById('f-notes').value.trim(),
  };

  if (editingId) {
    const idx = prompts.findIndex(p => p.id === editingId);
    prompts[idx] = { ...prompts[idx], ...data };
  } else {
    const newId = Math.max(0, ...prompts.map(p=>p.id)) + 1;
    prompts.push({ id: newId, ...data });
  }

  save(); closeModal(); renderTagFilters(); render();
}

load();
renderTagFilters();
render();
</script>
</body>
</html>
