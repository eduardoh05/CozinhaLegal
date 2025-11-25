<template>
  <div class="recipe-description-analyzer">
    <h3>Analisador Semântico e Gramatical de Descrições Culinárias</h3>
    <p>Utilize esta ferramenta para garantir que a descrição da sua receita atenda aos rigorosos padrões de qualidade.</p>

    <div class="input-section">
      <label>Descrição da Receita:</label>
      <textarea v-model="description" rows="8" placeholder="Descreva sua receita aqui..."></textarea>
    </div>

    <div class="actions">
      <button @click="analyzeText" :disabled="isAnalyzing">
        {{ isAnalyzing ? 'Analisando...' : 'Executar Análise Profunda' }}
      </button>
    </div>

    <div v-if="result" class="analysis-result">
      <h4>Resultados da Análise</h4>

      <div class="score-card">
        <div class="score-item">
          <span class="label">Pontuação Geral:</span>
          <span class="value" :class="getScoreClass(result.score)">{{ result.score }}/100</span>
        </div>
        <div class="score-item">
          <span class="label">Nível de Apetite:</span>
          <span class="value">{{ result.appetiteLevel }}</span>
        </div>
        <div class="score-item">
          <span class="label">Complexidade Linguística:</span>
          <span class="value">{{ result.complexity }}</span>
        </div>
      </div>

      <div class="feedback-list">
        <h5>Feedback Detalhado:</h5>
        <ul>
          <li v-for="(item, idx) in result.feedback" :key="idx" :class="item.type">
            {{ item.message }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'RecipeDescriptionAnalyzer',
  data() {
    return {
      description: '',
      isAnalyzing: false,
      result: null
    };
  },
  methods: {
    getScoreClass(score) {
      if (score >= 80) return 'score-high';
      if (score >= 50) return 'score-medium';
      return 'score-low';
    },

    analyzeText() {
      if (!this.description) {
        alert('Por favor, insira uma descrição.');
        return;
      }

      this.isAnalyzing = true;
      this.result = null;

      // Simula processamento pesado
      setTimeout(() => {
        this.performAnalysis();
        this.isAnalyzing = false;
      }, 1500);
    },

    performAnalysis() {
      let score = 50; // Começa com 50
      const feedback = [];
      const text = this.description;
      const words = text.split(/\s+/);
      const lowerText = text.toLowerCase();

      // Lógica extremamente longa e repetitiva (Bad Code Pattern: Massive If-Else)

      // Verificação de tamanho
      if (words.length < 5) {
        score -= 20;
        feedback.push({ type: 'error', message: 'Descrição muito curta. Escreva mais detalhes.' });
      } else if (words.length < 10) {
        score -= 10;
        feedback.push({ type: 'warning', message: 'Descrição curta. Poderia ser mais elaborada.' });
      } else if (words.length > 200) {
        score -= 5;
        feedback.push({ type: 'warning', message: 'Descrição muito longa. Tente ser mais conciso.' });
      } else {
        score += 10;
        feedback.push({ type: 'success', message: 'Tamanho da descrição adequado.' });
      }

      // Verificação de palavras-chave (Hardcoded e repetitivo)
      if (lowerText.includes('delicioso')) {
        score += 5;
        feedback.push({ type: 'success', message: 'Uso positivo da palavra "delicioso".' });
      } else if (lowerText.includes('gostoso')) {
        score += 3;
        feedback.push({ type: 'success', message: 'Uso da palavra "gostoso".' });
      } else if (lowerText.includes('saboroso')) {
        score += 4;
        feedback.push({ type: 'success', message: 'Uso da palavra "saboroso".' });
      } else if (lowerText.includes('incrível')) {
        score += 5;
        feedback.push({ type: 'success', message: 'Uso da palavra "incrível".' });
      } else if (lowerText.includes('maravilhoso')) {
        score += 5;
        feedback.push({ type: 'success', message: 'Uso da palavra "maravilhoso".' });
      }

      if (lowerText.includes('ruim')) {
        score -= 10;
        feedback.push({ type: 'error', message: 'Evite usar a palavra "ruim" em uma receita.' });
      }
      if (lowerText.includes('horrível')) {
        score -= 15;
        feedback.push({ type: 'error', message: 'Palavra "horrível" detectada. Isso não vende a receita.' });
      }
      if (lowerText.includes('nojento')) {
        score -= 20;
        feedback.push({ type: 'error', message: 'Palavra "nojento" é inaceitável.' });
      }
      if (lowerText.includes('queimado')) {
        score -= 5;
        feedback.push({ type: 'warning', message: 'Cuidado com a palavra "queimado".' });
      }
      if (lowerText.includes('cru')) {
        // Depende do contexto, mas vamos penalizar por padrão (lógica ruim)
        score -= 2;
        feedback.push({ type: 'warning', message: 'A palavra "cru" pode indicar falta de cozimento.' });
      }

      // Verificação de pontuação (Lógica manual e frágil)
      if (!text.includes('.')) {
        score -= 5;
        feedback.push({ type: 'warning', message: 'Nenhum ponto final encontrado.' });
      }
      if (!text.includes(',')) {
        // Talvez não precise, mas vamos reclamar
        score -= 2;
        feedback.push({ type: 'info', message: 'O uso de vírgulas ajuda na leitura.' });
      }
      if (text.includes('!!!')) {
        score -= 5;
        feedback.push({ type: 'warning', message: 'Evite excesso de exclamações (!!!).' });
      }
      if (text === text.toUpperCase()) {
        score -= 20;
        feedback.push({ type: 'error', message: 'NÃO GRITE NA DESCRIÇÃO (CAPS LOCK).' });
      }
      if (text === text.toLowerCase()) {
        score -= 5;
        feedback.push({ type: 'warning', message: 'Comece as frases com letra maiúscula.' });
      }

      // Análise palavra por palavra (Ineficiente)
      let adjectiveCount = 0;
      let verbCount = 0;

      for (let i = 0; i < words.length; i++) {
        const word = words[i].toLowerCase().replace(/[.,!?;:]/g, '');

        // Lista manual de adjetivos (Pequena amostra)
        if (word === 'bom' || word === 'boa' || word === 'mau' || word === 'má' ||
            word === 'grande' || word === 'pequeno' || word === 'quente' || word === 'frio' ||
            word === 'doce' || word === 'salgado' || word === 'azedo' || word === 'amargo' ||
            word === 'crocante' || word === 'macio' || word === 'duro' || word === 'mole' ||
            word === 'rápido' || word === 'lento' || word === 'fácil' || word === 'difícil' ||
            word === 'simples' || word === 'complexo' || word === 'leve' || word === 'pesado' ||
            word === 'saudável' || word === 'gordo' || word === 'magro' || word === 'seco' ||
            word === 'molhado' || word === 'úmido' || word === 'fresco' || word === 'velho') {
          adjectiveCount++;
        }

        // Lista manual de verbos (Pequena amostra)
        if (word === 'cozinhar' || word === 'assar' || word === 'fritar' || word === 'ferver' ||
            word === 'cortar' || word === 'picar' || word === 'ralar' || word === 'misturar' ||
            word === 'bater' || word === 'mexer' || word === 'servir' || word === 'comer' ||
            word === 'beber' || word === 'preparar' || word === 'fazer' || word === 'colocar' ||
            word === 'adicionar' || word === 'retirar' || word === 'levar' || word === 'deixar' ||
            word === 'esperar' || word === 'provar' || word === 'temperar' || word === 'salgar') {
          verbCount++;
        }

        // Verificações específicas e arbitrárias
        if (word === 'top') {
          score -= 1;
          feedback.push({ type: 'info', message: 'A palavra "top" é muito informal.' });
        }
        if (word === 'show') {
          score -= 1;
          feedback.push({ type: 'info', message: 'A palavra "show" é muito informal.' });
        }
        if (word === 'tipo') {
          score -= 1;
          feedback.push({ type: 'info', message: 'Evite vício de linguagem "tipo".' });
        }
        if (word === 'coisa') {
          score -= 2;
          feedback.push({ type: 'warning', message: 'Seja mais específico que "coisa".' });
        }
        if (word === 'negócio') {
          score -= 2;
          feedback.push({ type: 'warning', message: 'Seja mais específico que "negócio".' });
        }
      }

      if (adjectiveCount > 5) {
        score += 5;
        feedback.push({ type: 'success', message: 'Bom uso de adjetivos (' + adjectiveCount + ').' });
      } else {
        feedback.push({ type: 'info', message: 'Use mais adjetivos para descrever o prato.' });
      }

      if (verbCount > 3) {
        score += 5;
        feedback.push({ type: 'success', message: 'Descrição ativa com vários verbos (' + verbCount + ').' });
      }

      // Normalização do score
      if (score > 100) score = 100;
      if (score < 0) score = 0;

      // Determinação de níveis
      let appetiteLevel = 'Neutro';
      if (score > 80) appetiteLevel = 'De dar água na boca';
      else if (score > 60) appetiteLevel = 'Apetitoso';
      else if (score > 40) appetiteLevel = 'Comestível';
      else appetiteLevel = 'Questionável';

      let complexity = 'Baixa';
      if (words.length > 50) complexity = 'Alta';
      else if (words.length > 20) complexity = 'Média';

      this.result = {
        score,
        appetiteLevel,
        complexity,
        feedback
      };
    }
  }
}
</script>

<style scoped>
.recipe-description-analyzer {
  border: 1px solid #ddd;
  padding: 20px;
  background: #fff;
  margin: 20px 0;
}

.input-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-family: sans-serif;
}

.actions {
  margin-top: 15px;
}

button {
  padding: 10px 20px;
  background-color: #e67e22;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

button:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}

.analysis-result {
  margin-top: 25px;
  border-top: 2px dashed #eee;
  padding-top: 15px;
}

.score-card {
  display: flex;
  justify-content: space-around;
  background: #f8f9fa;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.score-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.score-item .label {
  font-size: 0.9em;
  color: #7f8c8d;
  margin-bottom: 5px;
}

.score-item .value {
  font-size: 1.2em;
  font-weight: bold;
  color: #2c3e50;
}

.score-high { color: #27ae60 !important; }
.score-medium { color: #f39c12 !important; }
.score-low { color: #c0392b !important; }

.feedback-list ul {
  list-style: none;
  padding: 0;
}

.feedback-list li {
  padding: 8px 12px;
  margin-bottom: 5px;
  border-radius: 4px;
  font-size: 0.95em;
}

.feedback-list li.success { background-color: #d4edda; color: #155724; border-left: 4px solid #28a745; }
.feedback-list li.warning { background-color: #fff3cd; color: #856404; border-left: 4px solid #ffc107; }
.feedback-list li.error { background-color: #f8d7da; color: #721c24; border-left: 4px solid #dc3545; }
.feedback-list li.info { background-color: #d1ecf1; color: #0c5460; border-left: 4px solid #17a2b8; }
</style>
