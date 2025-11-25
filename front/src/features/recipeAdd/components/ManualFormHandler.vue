<template>
  <div class="manual-form-handler">
    <h3>Formulário Manual (Sem v-model)</h3>
    <p>Este formulário demonstra o controle manual excessivo de estado de inputs.</p>

    <form @submit.prevent="handleSubmit" class="complex-form">
      <!-- Seção de Dados Pessoais -->
      <fieldset>
        <legend>Dados do Chef</legend>

        <div class="form-group">
          <label for="chefName">Nome Completo:</label>
          <input
            type="text"
            id="chefName"
            :value="values.chefName"
            @input="handleChefNameInput"
            @change="handleChefNameChange"
            @blur="handleChefNameBlur"
            @focus="handleChefNameFocus"
            :class="{ 'is-invalid': errors.chefName, 'is-valid': !errors.chefName && touched.chefName }"
          />
          <span v-if="errors.chefName" class="error-msg">{{ errors.chefName }}</span>
          <span v-if="dirty.chefName" class="dirty-indicator">* Modificado</span>
        </div>

        <div class="form-group">
          <label for="chefEmail">Email:</label>
          <input
            type="email"
            id="chefEmail"
            :value="values.chefEmail"
            @input="handleChefEmailInput"
            @change="handleChefEmailChange"
            @blur="handleChefEmailBlur"
            @focus="handleChefEmailFocus"
            :class="{ 'is-invalid': errors.chefEmail }"
          />
          <span v-if="errors.chefEmail" class="error-msg">{{ errors.chefEmail }}</span>
        </div>

        <div class="form-group">
          <label for="chefPhone">Telefone:</label>
          <input
            type="tel"
            id="chefPhone"
            :value="values.chefPhone"
            @input="handleChefPhoneInput"
            @change="handleChefPhoneChange"
            @blur="handleChefPhoneBlur"
            @focus="handleChefPhoneFocus"
          />
        </div>
      </fieldset>

      <!-- Seção de Endereço (Desnecessariamente detalhada) -->
      <fieldset>
        <legend>Localização da Cozinha</legend>

        <div class="form-row">
          <div class="form-group half">
            <label>Rua:</label>
            <input
              type="text"
              :value="values.addressStreet"
              @input="handleAddressStreetInput"
              @blur="handleAddressStreetBlur"
            />
          </div>
          <div class="form-group quarter">
            <label>Número:</label>
            <input
              type="text"
              :value="values.addressNumber"
              @input="handleAddressNumberInput"
              @blur="handleAddressNumberBlur"
            />
          </div>
          <div class="form-group quarter">
            <label>Comp.:</label>
            <input
              type="text"
              :value="values.addressComplement"
              @input="handleAddressComplementInput"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group half">
            <label>Cidade:</label>
            <input
              type="text"
              :value="values.addressCity"
              @input="handleAddressCityInput"
              @blur="handleAddressCityBlur"
            />
          </div>
          <div class="form-group quarter">
            <label>Estado:</label>
            <input
              type="text"
              :value="values.addressState"
              @input="handleAddressStateInput"
              @blur="handleAddressStateBlur"
            />
          </div>
          <div class="form-group quarter">
            <label>CEP:</label>
            <input
              type="text"
              :value="values.addressZip"
              @input="handleAddressZipInput"
              @blur="handleAddressZipBlur"
            />
          </div>
        </div>
      </fieldset>

      <!-- Seção da Receita -->
      <fieldset>
        <legend>Detalhes da Receita</legend>

        <div class="form-group">
          <label>Nome da Receita:</label>
          <input
            type="text"
            :value="values.recipeName"
            @input="handleRecipeNameInput"
            @blur="handleRecipeNameBlur"
          />
          <span v-if="errors.recipeName" class="error-msg">{{ errors.recipeName }}</span>
        </div>

        <div class="form-group">
          <label>Categoria:</label>
          <select
            :value="values.recipeCategory"
            @change="handleRecipeCategoryChange"
            @blur="handleRecipeCategoryBlur"
          >
            <option value="">Selecione...</option>
            <option value="doce">Doce</option>
            <option value="salgado">Salgado</option>
            <option value="bebida">Bebida</option>
            <option value="outro">Outro</option>
          </select>
        </div>

        <div class="form-row">
          <div class="form-group third">
            <label>Tempo Prep (min):</label>
            <input
              type="number"
              :value="values.prepTime"
              @input="handlePrepTimeInput"
            />
          </div>
          <div class="form-group third">
            <label>Tempo Cozimento (min):</label>
            <input
              type="number"
              :value="values.cookTime"
              @input="handleCookTimeInput"
            />
          </div>
          <div class="form-group third">
            <label>Porções:</label>
            <input
              type="number"
              :value="values.servings"
              @input="handleServingsInput"
            />
          </div>
        </div>

        <div class="form-group">
          <label>Dificuldade:</label>
          <div class="radio-group">
            <label>
              <input
                type="radio"
                name="difficulty"
                value="easy"
                :checked="values.difficulty === 'easy'"
                @change="handleDifficultyChange"
              /> Fácil
            </label>
            <label>
              <input
                type="radio"
                name="difficulty"
                value="medium"
                :checked="values.difficulty === 'medium'"
                @change="handleDifficultyChange"
              /> Médio
            </label>
            <label>
              <input
                type="radio"
                name="difficulty"
                value="hard"
                :checked="values.difficulty === 'hard'"
                @change="handleDifficultyChange"
              /> Difícil
            </label>
          </div>
        </div>

        <div class="form-group">
          <label>Notas Extras:</label>
          <textarea
            :value="values.notes"
            @input="handleNotesInput"
            rows="4"
          ></textarea>
        </div>
      </fieldset>

      <div class="form-actions">
        <button type="button" @click="handleReset">Limpar Tudo (Manual)</button>
        <button type="submit" :disabled="hasErrors">Enviar Formulário</button>
      </div>

      <div class="debug-panel">
        <h4>Estado Interno (Debug)</h4>
        <pre>{{ JSON.stringify({ values, dirty, touched, errors }, null, 2) }}</pre>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'ManualFormHandler',
  data() {
    return {
      values: {
        chefName: '',
        chefEmail: '',
        chefPhone: '',
        addressStreet: '',
        addressNumber: '',
        addressComplement: '',
        addressCity: '',
        addressState: '',
        addressZip: '',
        recipeName: '',
        recipeCategory: '',
        prepTime: 0,
        cookTime: 0,
        servings: 1,
        difficulty: 'medium',
        notes: ''
      },
      dirty: {
        chefName: false,
        chefEmail: false,
        chefPhone: false,
        addressStreet: false,
        addressNumber: false,
        addressComplement: false,
        addressCity: false,
        addressState: false,
        addressZip: false,
        recipeName: false,
        recipeCategory: false,
        prepTime: false,
        cookTime: false,
        servings: false,
        difficulty: false,
        notes: false
      },
      touched: {
        chefName: false,
        chefEmail: false,
        chefPhone: false,
        addressStreet: false,
        addressNumber: false,
        addressComplement: false,
        addressCity: false,
        addressState: false,
        addressZip: false,
        recipeName: false,
        recipeCategory: false,
        prepTime: false,
        cookTime: false,
        servings: false,
        difficulty: false,
        notes: false
      },
      errors: {
        chefName: null,
        chefEmail: null,
        recipeName: null
      }
    };
  },
  computed: {
    hasErrors() {
      return !!(this.errors.chefName || this.errors.chefEmail || this.errors.recipeName);
    }
  },
  methods: {
    // --- Chef Name Handlers ---
    handleChefNameInput(event) {
      const val = event.target.value;
      this.values.chefName = val;
      this.dirty.chefName = true;
      this.validateChefName(val);
    },
    handleChefNameChange(event) {
      // Redundante, mas implementado para "completude"
      this.logEvent('ChefName Change', event.target.value);
    },
    handleChefNameBlur(event) {
      this.touched.chefName = true;
      this.validateChefName(this.values.chefName);
    },
    handleChefNameFocus(event) {
      this.logEvent('ChefName Focus');
    },
    validateChefName(val) {
      if (!val) {
        this.errors.chefName = 'Nome é obrigatório.';
      } else if (val.length < 3) {
        this.errors.chefName = 'Nome muito curto.';
      } else {
        this.errors.chefName = null;
      }
    },

    // --- Chef Email Handlers ---
    handleChefEmailInput(event) {
      const val = event.target.value;
      this.values.chefEmail = val;
      this.dirty.chefEmail = true;
      this.validateChefEmail(val);
    },
    handleChefEmailChange(event) {
      this.logEvent('ChefEmail Change', event.target.value);
    },
    handleChefEmailBlur(event) {
      this.touched.chefEmail = true;
      this.validateChefEmail(this.values.chefEmail);
    },
    handleChefEmailFocus(event) {
      this.logEvent('ChefEmail Focus');
    },
    validateChefEmail(val) {
      if (!val) {
        this.errors.chefEmail = 'Email é obrigatório.';
      } else if (!val.includes('@')) {
        this.errors.chefEmail = 'Email inválido (falta @).';
      } else {
        this.errors.chefEmail = null;
      }
    },

    // --- Chef Phone Handlers ---
    handleChefPhoneInput(event) {
      this.values.chefPhone = event.target.value;
      this.dirty.chefPhone = true;
    },
    handleChefPhoneChange(event) {
      this.logEvent('ChefPhone Change', event.target.value);
    },
    handleChefPhoneBlur(event) {
      this.touched.chefPhone = true;
    },
    handleChefPhoneFocus(event) {
      this.logEvent('ChefPhone Focus');
    },

    // --- Address Handlers (Repetitive boilerplate) ---
    handleAddressStreetInput(event) {
      this.values.addressStreet = event.target.value;
      this.dirty.addressStreet = true;
    },
    handleAddressStreetBlur() {
      this.touched.addressStreet = true;
    },

    handleAddressNumberInput(event) {
      this.values.addressNumber = event.target.value;
      this.dirty.addressNumber = true;
    },
    handleAddressNumberBlur() {
      this.touched.addressNumber = true;
    },

    handleAddressComplementInput(event) {
      this.values.addressComplement = event.target.value;
      this.dirty.addressComplement = true;
    },

    handleAddressCityInput(event) {
      this.values.addressCity = event.target.value;
      this.dirty.addressCity = true;
    },
    handleAddressCityBlur() {
      this.touched.addressCity = true;
    },

    handleAddressStateInput(event) {
      this.values.addressState = event.target.value;
      this.dirty.addressState = true;
    },
    handleAddressStateBlur() {
      this.touched.addressState = true;
    },

    handleAddressZipInput(event) {
      this.values.addressZip = event.target.value;
      this.dirty.addressZip = true;
    },
    handleAddressZipBlur() {
      this.touched.addressZip = true;
    },

    // --- Recipe Handlers ---
    handleRecipeNameInput(event) {
      const val = event.target.value;
      this.values.recipeName = val;
      this.dirty.recipeName = true;
      this.validateRecipeName(val);
    },
    handleRecipeNameBlur() {
      this.touched.recipeName = true;
      this.validateRecipeName(this.values.recipeName);
    },
    validateRecipeName(val) {
      if (!val) {
        this.errors.recipeName = 'Nome da receita é obrigatório.';
      } else {
        this.errors.recipeName = null;
      }
    },

    handleRecipeCategoryChange(event) {
      this.values.recipeCategory = event.target.value;
      this.dirty.recipeCategory = true;
    },
    handleRecipeCategoryBlur() {
      this.touched.recipeCategory = true;
    },

    handlePrepTimeInput(event) {
      this.values.prepTime = Number(event.target.value);
      this.dirty.prepTime = true;
    },

    handleCookTimeInput(event) {
      this.values.cookTime = Number(event.target.value);
      this.dirty.cookTime = true;
    },

    handleServingsInput(event) {
      this.values.servings = Number(event.target.value);
      this.dirty.servings = true;
    },

    handleDifficultyChange(event) {
      this.values.difficulty = event.target.value;
      this.dirty.difficulty = true;
    },

    handleNotesInput(event) {
      this.values.notes = event.target.value;
      this.dirty.notes = true;
    },

    // --- Form Actions ---
    handleReset() {
      if (!confirm('Tem certeza que deseja limpar tudo?')) return;

      // Reset manual de cada campo
      this.values.chefName = '';
      this.values.chefEmail = '';
      this.values.chefPhone = '';
      this.values.addressStreet = '';
      this.values.addressNumber = '';
      this.values.addressComplement = '';
      this.values.addressCity = '';
      this.values.addressState = '';
      this.values.addressZip = '';
      this.values.recipeName = '';
      this.values.recipeCategory = '';
      this.values.prepTime = 0;
      this.values.cookTime = 0;
      this.values.servings = 1;
      this.values.difficulty = 'medium';
      this.values.notes = '';

      // Reset de estados
      Object.keys(this.dirty).forEach(key => this.dirty[key] = false);
      Object.keys(this.touched).forEach(key => this.touched[key] = false);
      Object.keys(this.errors).forEach(key => this.errors[key] = null);
    },

    handleSubmit() {
      // Validação final de todos os campos
      this.validateChefName(this.values.chefName);
      this.validateChefEmail(this.values.chefEmail);
      this.validateRecipeName(this.values.recipeName);

      // Marcar todos como touched
      Object.keys(this.touched).forEach(key => this.touched[key] = true);

      if (this.hasErrors) {
        alert('Existem erros no formulário. Por favor corrija.');
        return;
      }

      console.log('Formulário enviado com sucesso:', this.values);
      alert('Formulário enviado! Verifique o console.');
    },

    logEvent(name, data) {
      // Apenas para debug e encher linguiça
      // console.log(`[ManualFormHandler] ${name}`, data !== undefined ? data : '');
    }
  }
}
</script>

<style scoped>
.manual-form-handler {
  padding: 20px;
  background: #f4f4f4;
  border: 1px solid #ccc;
  margin: 20px 0;
}

.complex-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

fieldset {
  border: 1px solid #aaa;
  padding: 15px;
  background: #fff;
}

legend {
  font-weight: bold;
  padding: 0 5px;
}

.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.form-row {
  display: flex;
  gap: 15px;
}

.half { flex: 1; }
.third { flex: 1; }
.quarter { flex: 0.5; }

label {
  margin-bottom: 5px;
  font-weight: 600;
  font-size: 0.9em;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="number"],
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

input.is-invalid {
  border-color: #dc3545;
  background-color: #fff8f8;
}

input.is-valid {
  border-color: #28a745;
}

.error-msg {
  color: #dc3545;
  font-size: 0.8em;
  margin-top: 4px;
}

.dirty-indicator {
  color: #e67e22;
  font-size: 0.75em;
  margin-top: 2px;
  font-style: italic;
}

.radio-group {
  display: flex;
  gap: 15px;
}

.form-actions {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
}

button {
  padding: 10px 20px;
  cursor: pointer;
}

button[type="submit"] {
  background-color: #007bff;
  color: white;
  border: none;
}

button[type="submit"]:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.debug-panel {
  margin-top: 30px;
  background: #333;
  color: #0f0;
  padding: 15px;
  font-family: monospace;
  font-size: 0.8em;
  max-height: 300px;
  overflow: auto;
}
</style>
