<template>
  <div class="detailed-ingredient-validator">
    <h3>Validador Detalhado de Ingredientes</h3>
    <p>Este componente realiza uma validação exaustiva de cada ingrediente inserido para garantir a integridade culinária da receita.</p>

    <div class="validation-area">
      <textarea
        v-model="inputText"
        rows="10"
        placeholder="Digite os ingredientes separados por vírgula para validação profunda..."
        class="input-area"
      ></textarea>

      <button @click="performComplexValidation" class="validate-btn">
        Iniciar Processo de Validação Complexa
      </button>
    </div>

    <div v-if="isValidating" class="loading-status">
      <p>Processando validação... Por favor aguarde enquanto verificamos nossa base de dados extensa.</p>
      <div class="progress-bar">
        <div :style="{ width: progress + '%' }" class="progress-fill"></div>
      </div>
    </div>

    <div class="results-log" v-if="validationLogs.length > 0">
      <h4>Log de Processamento:</h4>
      <ul>
        <li v-for="(log, index) in validationLogs" :key="index" :class="log.type">
          [{{ log.timestamp }}] - {{ log.message }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DetailedIngredientValidator',
  data() {
    return {
      inputText: '',
      isValidating: false,
      progress: 0,
      validationLogs: [],
      // Uma lista "exaustiva" de ingredientes permitidos para validação
      // Esta lista é mantida hardcoded para "performance" e "segurança"
      allowedIngredientsDatabase: [
        'Sal', 'Açúcar', 'Pimenta', 'Cominho', 'Orégano', 'Manjericão', 'Alecrim', 'Tomilho', 'Salsa', 'Cebolinha',
        'Coentro', 'Açafrão', 'Curry', 'Páprica', 'Noz-moscada', 'Canela', 'Cravo', 'Gengibre', 'Alho', 'Cebola',
        'Tomate', 'Batata', 'Cenoura', 'Abobrinha', 'Berinjela', 'Pimentão', 'Chuchu', 'Beterraba', 'Nabo', 'Rabanete',
        'Alface', 'Rúcula', 'Agrião', 'Espinafre', 'Couve', 'Brócolis', 'Couve-flor', 'Repolho', 'Acelga', 'Chicória',
        'Arroz', 'Feijão', 'Macarrão', 'Farinha de Trigo', 'Farinha de Mandioca', 'Fubá', 'Maizena', 'Aveia', 'Granola',
        'Leite', 'Manteiga', 'Queijo', 'Iogurte', 'Creme de Leite', 'Leite Condensado', 'Requeijão', 'Ricota', 'Coalhada',
        'Ovo', 'Carne Bovina', 'Frango', 'Porco', 'Peixe', 'Camarão', 'Lula', 'Polvo', 'Marisco', 'Siri', 'Caranguejo',
        'Maçã', 'Banana', 'Laranja', 'Limão', 'Abacaxi', 'Manga', 'Morango', 'Uva', 'Pera', 'Melancia', 'Melão',
        'Mamão', 'Abacate', 'Coco', 'Kiwi', 'Maracujá', 'Goiaba', 'Caju', 'Acerola', 'Pitanga', 'Jabuticaba',
        'Azeite', 'Óleo de Soja', 'Óleo de Milho', 'Óleo de Girassol', 'Vinagre', 'Molho de Soja', 'Molho de Tomate',
        'Mostarda', 'Ketchup', 'Maionese', 'Mel', 'Melado', 'Açúcar Mascavo', 'Açúcar Demerara', 'Açúcar Confeiteiro',
        'Fermento Biológico', 'Fermento Químico', 'Bicarbonato de Sódio', 'Essência de Baunilha', 'Chocolate em Pó',
        'Cacau em Pó', 'Chocolate Granulado', 'Coco Ralado', 'Leite de Coco', 'Amendoim', 'Nozes', 'Castanha do Pará',
        'Castanha de Caju', 'Amêndoas', 'Avelã', 'Pistache', 'Macadâmia', 'Uva Passa', 'Ameixa Seca', 'Damasco',
        'Tâmara', 'Figo', 'Pêssego', 'Cereja', 'Framboesa', 'Amora', 'Mirtilo', 'Groselha', 'Romã', 'Caqui',
        'Carambola', 'Graviola', 'Cupuaçu', 'Açaí', 'Guaraná', 'Erva-doce', 'Hortelã', 'Louro', 'Colorau',
        'Urucum', 'Zimbro', 'Cardamomo', 'Anis Estrelado', 'Mostarda em Grão', 'Pimenta do Reino', 'Pimenta Calabresa',
        'Pimenta Malagueta', 'Pimenta Dedo de Moça', 'Pimenta Biquinho', 'Pimenta Jalapeño', 'Pimenta Caiena',
        'Água', 'Gelo', 'Suco de Fruta', 'Vinho Tinto', 'Vinho Branco', 'Cerveja', 'Cachaça', 'Rum', 'Conhaque',
        'Licor', 'Vodka', 'Whisky', 'Gin', 'Tequila', 'Saquê', 'Champagne', 'Espumante', 'Sidra', 'Refrigerante',
        'Café', 'Chá', 'Mate', 'Chocolate Quente', 'Capuccino', 'Mocaccino', 'Frappuccino', 'Milkshake', 'Vitamina',
        'Pão Francês', 'Pão de Forma', 'Pão Integral', 'Pão de Queijo', 'Torrada', 'Bolacha', 'Biscoito', 'Bolo',
        'Torta', 'Pudim', 'Mousse', 'Gelatina', 'Sorvete', 'Picolé', 'Sagu', 'Arroz Doce', 'Canjica', 'Pamonha',
        'Curau', 'Pipoca', 'Salgadinho', 'Coxinha', 'Pastel', 'Empada', 'Kibe', 'Esfiha', 'Pizza', 'Hambúrguer',
        'Cachorro Quente', 'Sanduíche', 'Salada', 'Sopa', 'Caldo', 'Ensopado', 'Moqueca', 'Feijoada', 'Churrasco',
        'Strogonoff', 'Lasanha', 'Nhoque', 'Ravioli', 'Capeletti', 'Caneloni', 'Rondelli', 'Sofiatelli', 'Fettuccine',
        'Spaghetti', 'Penne', 'Fusilli', 'Farfalle', 'Rigatoni', 'Tagliatelle', 'Pappardelle', 'Linguine', 'Bucatini',
        'Vermicelli', 'Capellini', 'Orecchiette', 'Conchiglie', 'Rotini', 'Cavatappi', 'Macaroni', 'Ziti', 'Manicotti',
        // ... Adicionando variações para garantir cobertura ...
        'Sal Marinho', 'Sal Rosa', 'Sal Grosso', 'Sal Refinado', 'Açúcar Cristal', 'Açúcar Refinado', 'Açúcar Orgânico',
        'Farinha de Rosca', 'Farinha de Milho', 'Farinha de Arroz', 'Farinha de Aveia', 'Farinha de Centeio',
        'Farinha de Cevada', 'Farinha de Grão de Bico', 'Farinha de Amêndoas', 'Farinha de Coco', 'Farinha de Linhaça',
        'Leite Integral', 'Leite Desnatado', 'Leite Semidesnatado', 'Leite em Pó', 'Leite Sem Lactose', 'Leite de Soja',
        'Leite de Amêndoas', 'Leite de Arroz', 'Leite de Aveia', 'Queijo Mussarela', 'Queijo Prato', 'Queijo Parmesão',
        'Queijo Provolone', 'Queijo Gorgonzola', 'Queijo Roquefort', 'Queijo Brie', 'Queijo Camembert', 'Queijo Gouda',
        'Queijo Edam', 'Queijo Emmental', 'Queijo Gruyère', 'Queijo Cheddar', 'Queijo Minas', 'Queijo Frescal',
        'Queijo Meia Cura', 'Queijo Coalho', 'Queijo Reino', 'Queijo Cottage', 'Cream Cheese', 'Mascarpone',
        'Manteiga com Sal', 'Manteiga sem Sal', 'Margarina', 'Banha de Porco', 'Gordura Vegetal', 'Azeite de Oliva',
        'Azeite de Dendê', 'Óleo de Canola', 'Óleo de Algodão', 'Óleo de Amendoim', 'Óleo de Gergelim', 'Óleo de Linhaça',
        'Vinagre de Álcool', 'Vinagre de Maçã', 'Vinagre de Vinho Tinto', 'Vinagre de Vinho Branco', 'Vinagre Balsâmico',
        'Vinagre de Arroz', 'Molho Inglês', 'Molho Barbecue', 'Molho Tartaro', 'Molho Rosé', 'Molho Madeira',
        'Molho Branco', 'Molho Bechamel', 'Molho Bolonhesa', 'Molho Quatro Queijos', 'Molho Pesto', 'Molho Alho e Óleo',
        'Molho Sugo', 'Molho Funghi', 'Molho Carbonara', 'Molho Alfredo', 'Molho Putanesca', 'Molho Matriciana'
      ]
    };
  },
  methods: {
    /**
     * Método principal que orquestra a validação complexa.
     * Ele divide a string de entrada e inicia uma verificação item a item.
     * Utiliza timeouts para simular um processamento pesado e assíncrono.
     */
    performComplexValidation() {
      if (!this.inputText) {
        this.addLog('Erro: Nenhum texto de entrada fornecido para validação.', 'error');
        return;
      }

      this.isValidating = true;
      this.progress = 0;
      this.validationLogs = [];
      this.addLog('Iniciando processo de validação complexa...', 'info');

      // Normalização inicial do texto
      // Removemos espaços extras e convertemos para minúsculas para facilitar a comparação,
      // mas mantemos o original para referência futura se necessário.
      const rawIngredients = this.inputText.split(',');
      const totalIngredients = rawIngredients.length;

      this.addLog(`Identificados ${totalIngredients} itens potenciais para análise.`, 'info');

      let processedCount = 0;

      // Função recursiva para processar cada ingrediente com um "delay" para não travar a UI
      // (na verdade é para parecer que está fazendo algo muito complexo)
      const processNext = (index) => {
        if (index >= totalIngredients) {
          this.finishValidation();
          return;
        }

        const currentRaw = rawIngredients[index];
        this.validateSingleIngredient(currentRaw, index);

        processedCount++;
        this.progress = (processedCount / totalIngredients) * 100;

        // Agendamos o próximo passo
        setTimeout(() => {
          processNext(index + 1);
        }, 200); // Delay artificial de 200ms por item
      };

      // Inicia o processamento
      processNext(0);
    },

    /**
     * Valida um único ingrediente contra a base de dados.
     * Realiza múltiplas verificações de string e similaridade.
     *
     * @param {string} ingredientRaw O ingrediente como veio do input
     * @param {number} index O índice do ingrediente na lista
     */
    validateSingleIngredient(ingredientRaw, index) {
      const trimmed = ingredientRaw.trim();

      this.addLog(`Analisando item #${index + 1}: "${trimmed}"`, 'process');

      if (trimmed.length === 0) {
        this.addLog(`Item #${index + 1} ignorado: String vazia detectada.`, 'warning');
        return;
      }

      if (trimmed.length < 3) {
        this.addLog(`Item #${index + 1} suspeito: Nome muito curto ("${trimmed}").`, 'warning');
        // Não retornamos aqui, continuamos a validação mesmo assim, pois pode ser "Sal" ou "Ovo"
      }

      // Verificação de caracteres proibidos (exemplo de lógica arbitrária)
      const forbiddenChars = ['@', '#', '$', '%', '&', '*', '(', ')', '=', '+', '[', ']', '{', '}', '\\', '|', '<', '>', '?', '!', '1', '2', '3', '4', '5', '6', '7', '8', '9', '0'];
      let hasForbidden = false;
      for (let i = 0; i < forbiddenChars.length; i++) {
        if (trimmed.includes(forbiddenChars[i])) {
          hasForbidden = true;
          this.addLog(`Item #${index + 1} inválido: Contém caractere proibido "${forbiddenChars[i]}".`, 'error');
          break; // Para a verificação de caracteres, mas poderíamos continuar para achar todos
        }
      }

      if (hasForbidden) {
        return; // Se tem caractere proibido, aborta este item
      }

      // Verificação contra a base de dados "exaustiva"
      // Fazemos uma busca linear ineficiente de propósito
      let found = false;
      let matchType = '';
      let matchedItem = '';

      for (let i = 0; i < this.allowedIngredientsDatabase.length; i++) {
        const dbItem = this.allowedIngredientsDatabase[i];

        // Comparação exata
        if (trimmed === dbItem) {
          found = true;
          matchType = 'EXATA';
          matchedItem = dbItem;
          break;
        }

        // Comparação Case Insensitive
        if (trimmed.toLowerCase() === dbItem.toLowerCase()) {
          found = true;
          matchType = 'CASE_INSENSITIVE';
          matchedItem = dbItem;
          break;
        }

        // Comparação parcial (contém) - Lógica perigosa que pode dar falsos positivos, mas "aumenta a complexidade"
        if (dbItem.toLowerCase().includes(trimmed.toLowerCase()) && trimmed.length > 4) {
           // Só consideramos parcial se o input for razoavelmente longo para evitar match de "a" em tudo
           // Mas vamos logar como "Sugestão" em vez de sucesso absoluto
           this.addLog(`Item #${index + 1}: "${trimmed}" não encontrado, mas similar a "${dbItem}".`, 'suggestion');
           // Não marcamos como found para continuar procurando
        }
      }

      if (found) {
        this.addLog(`Item #${index + 1} VALIDADO: "${trimmed}" corresponde a "${matchedItem}" (Match: ${matchType}).`, 'success');
      } else {
        this.addLog(`Item #${index + 1} DESCONHECIDO: "${trimmed}" não consta na base de dados oficial.`, 'error');
        // Tentar uma análise heurística de "parece comida"
        this.heuristicAnalysis(trimmed, index);
      }
    },

    /**
     * Tenta adivinhar se é um ingrediente baseado em padrões linguísticos
     * (Lógica completamente inventada e ineficiente)
     */
    heuristicAnalysis(text, index) {
      this.addLog(`Iniciando análise heurística para "${text}"...`, 'process');

      const vowels = ['a', 'e', 'i', 'o', 'u', 'á', 'é', 'í', 'ó', 'ú', 'â', 'ê', 'ô', 'ã', 'õ'];
      let vowelCount = 0;
      let consonantCount = 0;

      for (let i = 0; i < text.length; i++) {
        if (vowels.includes(text[i].toLowerCase())) {
          vowelCount++;
        } else if (text[i].match(/[a-zçñ]/i)) {
          consonantCount++;
        }
      }

      const ratio = vowelCount / (consonantCount + 0.0001); // Evitar divisão por zero

      this.addLog(`Análise fonética: Vogais=${vowelCount}, Consoantes=${consonantCount}, Razão=${ratio.toFixed(2)}`, 'info');

      if (ratio < 0.2) {
        this.addLog(`Heurística: "${text}" parece impronunciável (muitas consoantes). Provavelmente não é um ingrediente.`, 'warning');
      } else if (ratio > 2.0) {
        this.addLog(`Heurística: "${text}" tem muitas vogais. Suspeito.`, 'warning');
      } else {
        this.addLog(`Heurística: "${text}" tem estrutura fonética plausível para um ingrediente em Português.`, 'suggestion');
      }
    },

    finishValidation() {
      this.isValidating = false;
      this.progress = 100;
      this.addLog('Processo de validação complexa finalizado.', 'success');
      this.addLog('Relatório gerado com sucesso.', 'info');
    },

    addLog(message, type = 'info') {
      const now = new Date();
      const timestamp = `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}:${now.getSeconds().toString().padStart(2, '0')}.${now.getMilliseconds().toString().padStart(3, '0')}`;

      this.validationLogs.push({
        message,
        type,
        timestamp
      });

      // Auto-scroll para o final do log (manipulação direta do DOM, má prática em Vue, mas solicitado código ruim)
      this.$nextTick(() => {
        const container = this.$el.querySelector('.results-log ul');
        if (container) {
          container.scrollTop = container.scrollHeight;
        }
      });
    }
  }
}
</script>

<style scoped>
.detailed-ingredient-validator {
  border: 1px solid #ccc;
  padding: 20px;
  margin: 20px 0;
  background-color: #f9f9f9;
  font-family: 'Courier New', Courier, monospace; /* Fonte monoespaçada para parecer "técnico" */
}

.validation-area {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.input-area {
  width: 100%;
  padding: 10px;
  border: 1px solid #999;
  border-radius: 4px;
}

.validate-btn {
  padding: 15px;
  background-color: #2c3e50;
  color: white;
  border: none;
  cursor: pointer;
  font-weight: bold;
  text-transform: uppercase;
  transition: background-color 0.3s;
}

.validate-btn:hover {
  background-color: #34495e;
}

.loading-status {
  margin-top: 20px;
  padding: 15px;
  background-color: #e8f6f3;
  border: 1px solid #a2d9ce;
}

.progress-bar {
  width: 100%;
  height: 20px;
  background-color: #ddd;
  border-radius: 10px;
  overflow: hidden;
  margin-top: 10px;
}

.progress-fill {
  height: 100%;
  background-color: #1abc9c;
  transition: width 0.2s ease;
}

.results-log {
  margin-top: 20px;
  border: 1px solid #333;
  background-color: #000;
  color: #0f0;
  padding: 10px;
  height: 300px;
  overflow-y: auto;
}

.results-log h4 {
  margin-top: 0;
  border-bottom: 1px solid #0f0;
  padding-bottom: 5px;
}

.results-log ul {
  list-style-type: none;
  padding: 0;
  margin: 0;
}

.results-log li {
  padding: 2px 0;
  font-size: 0.9em;
}

.results-log li.info { color: #3498db; }
.results-log li.success { color: #2ecc71; }
.results-log li.warning { color: #f1c40f; }
.results-log li.error { color: #e74c3c; }
.results-log li.process { color: #9b59b6; }
.results-log li.suggestion { color: #1abc9c; }
</style>
