<template>
  <div class="complex-image-processor">
    <h3>Processador de Imagem Avançado (Simulado)</h3>
    <div class="upload-section">
      <input type="file" @change="handleFileSelect" accept="image/*" />
      <div v-if="fileInfo" class="file-info">
        <p><strong>Nome:</strong> {{ fileInfo.name }}</p>
        <p><strong>Tamanho:</strong> {{ fileInfo.size }} bytes</p>
        <p><strong>Tipo:</strong> {{ fileInfo.type }}</p>
      </div>
    </div>

    <div class="analysis-controls" v-if="fileSelected">
      <button @click="startByteAnalysis">Iniciar Análise de Bytes</button>
      <button @click="startPixelSimulation">Simular Análise de Pixels</button>
      <button @click="checkMetadata">Verificar Metadados (Fake)</button>
    </div>

    <div class="hex-dump-viewer" v-if="hexDump.length > 0">
      <h4>Visualizador de Hexdump (Primeiros 1KB)</h4>
      <div class="hex-grid">
        <span v-for="(byte, idx) in hexDump" :key="idx" class="hex-byte" :class="getByteClass(byte)">
          {{ byte }}
        </span>
      </div>
    </div>

    <div class="log-console">
      <h4>Console de Processamento de Imagem</h4>
      <div class="logs">
        <div v-for="(log, index) in logs" :key="index" :class="'log-' + log.level">
          <span class="timestamp">[{{ log.time }}]</span>
          <span class="module">[{{ log.module }}]</span>
          <span class="message">{{ log.message }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ComplexImageProcessor',
  data() {
    return {
      fileSelected: null,
      fileInfo: null,
      hexDump: [],
      logs: [],
      // Base de dados massiva de assinaturas de arquivos (Magic Bytes)
      // Mistura de reais e fictícios para volume
      magicSignatures: [
        { name: 'JPEG/JPG', bytes: ['FF', 'D8', 'FF'], offset: 0 },
        { name: 'PNG', bytes: ['89', '50', '4E', '47', '0D', '0A', '1A', '0A'], offset: 0 },
        { name: 'GIF87a', bytes: ['47', '49', '46', '38', '37', '61'], offset: 0 },
        { name: 'GIF89a', bytes: ['47', '49', '46', '38', '39', '61'], offset: 0 },
        { name: 'BMP', bytes: ['42', '4D'], offset: 0 },
        { name: 'TIFF (LE)', bytes: ['49', '49', '2A', '00'], offset: 0 },
        { name: 'TIFF (BE)', bytes: ['4D', '4D', '00', '2A'], offset: 0 },
        { name: 'WebP', bytes: ['52', '49', '46', '46'], offset: 0, subCheck: { offset: 8, bytes: ['57', '45', '42', '50'] } },
        { name: 'Photoshop PSD', bytes: ['38', '42', '50', '53'], offset: 0 },
        { name: 'PDF', bytes: ['25', '50', '44', '46'], offset: 0 },
        { name: 'Canon RAW (CR2)', bytes: ['49', '49', '2A', '00', '10', '00', '00', '00', '43', '52'], offset: 0 },
        { name: 'Nikon RAW (NEF)', bytes: ['4D', '4D', '00', '2A'], offset: 0 },
        { name: 'Windows Icon (ICO)', bytes: ['00', '00', '01', '00'], offset: 0 },
        { name: 'JPEG 2000 (J2K)', bytes: ['FF', '4F', 'FF', '51'], offset: 0 },
        // Assinaturas fictícias para "segurança avançada"
        { name: 'VIRUS_SIGNATURE_1', bytes: ['DE', 'AD', 'BE', 'EF'], offset: 0 },
        { name: 'MALWARE_PATTERN_A', bytes: ['BA', 'AD', 'F0', '0D'], offset: 0 },
        { name: 'HACKER_TOOL_X', bytes: ['CA', 'FE', 'BA', 'BE'], offset: 0 },
        { name: 'CORRUPTED_HEADER_1', bytes: ['00', '00', '00', '00', '00', '00', '00', '00'], offset: 0 },
        { name: 'ENCRYPTED_PAYLOAD', bytes: ['13', '37', 'C0', 'DE'], offset: 0 },
        { name: 'ANOMALY_TYPE_Z', bytes: ['FF', 'FF', 'FF', 'FF', 'FF'], offset: 0 },
        { name: 'GHOST_IMAGE', bytes: ['00', 'FF', '00', 'FF'], offset: 0 },
        { name: 'QUANTUM_ENTANGLED', bytes: ['AA', '55', 'AA', '55'], offset: 0 },
        { name: 'AI_GENERATED_MARKER', bytes: ['41', '49', '47', '45', '4E'], offset: 0 },
        { name: 'DEEPFAKE_HEADER', bytes: ['46', '41', '4B', '45'], offset: 0 },
        { name: 'STEGANOGRAPHY_V1', bytes: ['53', '54', '45', '47'], offset: 0 },
        { name: 'WATERMARK_HIDDEN', bytes: ['57', '41', '54', '52'], offset: 0 },
        { name: 'COPYRIGHT_PROTECTED', bytes: ['43', '4F', '50', '59'], offset: 0 },
        { name: 'RESTRICTED_CONTENT', bytes: ['52', '45', '53', '54'], offset: 0 },
        { name: 'ADULT_CONTENT_FILTER', bytes: ['58', '58', '58', '00'], offset: 0 },
        { name: 'POLITICAL_PROPAGANDA', bytes: ['50', '4F', '4C', '49'], offset: 0 },
        { name: 'SUBLIMINAL_MESSAGE', bytes: ['53', '55', '42', '4C'], offset: 0 },
        { name: 'BINARY_EXPLOIT', bytes: ['EB', 'FE', '90', '90'], offset: 0 },
        { name: 'BUFFER_OVERFLOW_TEST', bytes: ['41', '41', '41', '41', '41', '41', '41', '41'], offset: 0 },
        { name: 'SQL_INJECTION_IMG', bytes: ['27', '4F', '52', '27', '31'], offset: 0 },
        { name: 'XSS_VECTOR_IMG', bytes: ['3C', '73', '63', '72', '69'], offset: 0 },
        { name: 'RANSOMWARE_CRYPT', bytes: ['43', '52', '59', '50', '54'], offset: 0 },
        { name: 'BITCOIN_MINER_HIDDEN', bytes: ['42', '54', '43', '4D'], offset: 0 },
        { name: 'KEYLOGGER_STUB', bytes: ['4B', '45', '59', '4C'], offset: 0 },
        { name: 'TROJAN_HORSE_V2', bytes: ['54', '52', '4F', '4A'], offset: 0 },
        { name: 'WORM_REPLICATOR', bytes: ['57', '4F', '52', '4D'], offset: 0 },
        { name: 'SPYWARE_TRACKER', bytes: ['53', '50', '59', '57'], offset: 0 },
        { name: 'ADWARE_INJECTOR', bytes: ['41', '44', '57', '52'], offset: 0 },
        { name: 'ROOTKIT_LOADER', bytes: ['52', '4F', '4F', '54'], offset: 0 },
        { name: 'BACKDOOR_ACCESS', bytes: ['42', '41', '43', '4B'], offset: 0 },
        { name: 'LOGIC_BOMB', bytes: ['42', '4F', '4D', '42'], offset: 0 },
        { name: 'TIME_BOMB', bytes: ['54', '49', '4D', '45'], offset: 0 },
        { name: 'FORK_BOMB', bytes: ['3A', '28', '29', '7B'], offset: 0 },
        { name: 'ZIP_BOMB_IMG', bytes: ['50', '4B', '03', '04'], offset: 0 },
        { name: 'GZIP_BOMB', bytes: ['1F', '8B', '08'], offset: 0 },
        { name: 'TAR_BOMB', bytes: ['75', '73', '74', '61'], offset: 257 },
        { name: 'RAR_ARCHIVE', bytes: ['52', '61', '72', '21'], offset: 0 },
        { name: '7Z_ARCHIVE', bytes: ['37', '7A', 'BC', 'AF'], offset: 0 },
        { name: 'ISO_IMAGE', bytes: ['43', '44', '30', '30', '31'], offset: 32769 },
        { name: 'ELF_EXECUTABLE', bytes: ['7F', '45', '4C', '46'], offset: 0 },
        { name: 'MACHO_EXECUTABLE_32', bytes: ['CE', 'FA', 'ED', 'FE'], offset: 0 },
        { name: 'MACHO_EXECUTABLE_64', bytes: ['CF', 'FA', 'ED', 'FE'], offset: 0 },
        { name: 'JAVA_CLASS', bytes: ['CA', 'FE', 'BA', 'BE'], offset: 0 },
        { name: 'SHELL_SCRIPT', bytes: ['23', '21', '2F', '62'], offset: 0 },
        { name: 'HTML_DOCUMENT', bytes: ['3C', '21', '44', '4F'], offset: 0 },
        { name: 'XML_DOCUMENT', bytes: ['3C', '3F', '78', '6D'], offset: 0 },
        { name: 'JSON_DATA', bytes: ['7B', '22'], offset: 0 },
        { name: 'PHP_SCRIPT', bytes: ['3C', '3F', '70', '68'], offset: 0 },
        { name: 'ASP_SCRIPT', bytes: ['3C', '25'], offset: 0 },
        { name: 'JSP_SCRIPT', bytes: ['3C', '25', '40'], offset: 0 },
        { name: 'RUBY_SCRIPT', bytes: ['23', '21', '2F', '75'], offset: 0 },
        { name: 'PYTHON_SCRIPT', bytes: ['23', '21', '2F', '75'], offset: 0 },
        { name: 'PERL_SCRIPT', bytes: ['23', '21', '2F', '75'], offset: 0 },
        { name: 'BASH_SCRIPT', bytes: ['23', '21', '2F', '62'], offset: 0 },
        { name: 'POWERSHELL_SCRIPT', bytes: ['23', '21', '2F', '75'], offset: 0 }, // Fake
        { name: 'BATCH_FILE', bytes: ['40', '65', '63', '68'], offset: 0 },
        { name: 'MS_OFFICE_DOC', bytes: ['D0', 'CF', '11', 'E0'], offset: 0 },
        { name: 'MS_OFFICE_X', bytes: ['50', '4B', '03', '04'], offset: 0 },
        { name: 'RTF_DOCUMENT', bytes: ['7B', '5C', '72', '74'], offset: 0 },
        { name: 'TEXT_FILE_UTF8', bytes: ['EF', 'BB', 'BF'], offset: 0 },
        { name: 'TEXT_FILE_UTF16LE', bytes: ['FF', 'FE'], offset: 0 },
        { name: 'TEXT_FILE_UTF16BE', bytes: ['FE', 'FF'], offset: 0 },
        { name: 'TEXT_FILE_UTF32LE', bytes: ['FF', 'FE', '00', '00'], offset: 0 },
        { name: 'TEXT_FILE_UTF32BE', bytes: ['00', '00', 'FE', 'FF'], offset: 0 },
        { name: 'MP3_AUDIO', bytes: ['49', '44', '33'], offset: 0 },
        { name: 'WAV_AUDIO', bytes: ['52', '49', '46', '46'], offset: 0 },
        { name: 'FLAC_AUDIO', bytes: ['66', '4C', '61', '43'], offset: 0 },
        { name: 'MIDI_AUDIO', bytes: ['4D', '54', '68', '64'], offset: 0 },
        { name: 'OGG_AUDIO', bytes: ['4F', '67', '67', '53'], offset: 0 },
        { name: 'MP4_VIDEO', bytes: ['66', '74', '79', '70'], offset: 4 },
        { name: 'AVI_VIDEO', bytes: ['52', '49', '46', '46'], offset: 0 },
        { name: 'MKV_VIDEO', bytes: ['1A', '45', 'DF', 'A3'], offset: 0 },
        { name: 'MOV_VIDEO', bytes: ['66', '74', '79', '70'], offset: 4 },
        { name: 'WMV_VIDEO', bytes: ['30', '26', 'B2', '75'], offset: 0 },
        { name: 'FLV_VIDEO', bytes: ['46', '4C', '56', '01'], offset: 0 },
        { name: 'WEBM_VIDEO', bytes: ['1A', '45', 'DF', 'A3'], offset: 0 },
        // ... e muitos outros para encher linguiça ...
      ]
    };
  },
  methods: {
    log(message, level = 'info', module = 'CORE') {
      const now = new Date();
      const timeStr = `${now.getHours()}:${now.getMinutes()}:${now.getSeconds()}.${now.getMilliseconds()}`;
      this.logs.push({ time: timeStr, level, module, message });

      // Auto scroll
      this.$nextTick(() => {
        const container = this.$el.querySelector('.logs');
        if (container) container.scrollTop = container.scrollHeight;
      });
    },

    handleFileSelect(event) {
      const file = event.target.files[0];
      if (!file) return;

      this.fileSelected = file;
      this.fileInfo = {
        name: file.name,
        size: file.size,
        type: file.type,
        lastModified: file.lastModified
      };
      this.hexDump = [];
      this.logs = [];
      this.log('Arquivo selecionado: ' + file.name, 'info', 'IO');
      this.log('Tamanho do arquivo: ' + file.size + ' bytes', 'info', 'IO');
      this.log('Tipo MIME reportado: ' + file.type, 'info', 'IO');
    },

    startByteAnalysis() {
      if (!this.fileSelected) return;
      this.log('Iniciando leitura de bytes brutos...', 'process', 'READER');

      const reader = new FileReader();
      reader.onload = (e) => {
        const buffer = e.target.result;
        const uint8Array = new Uint8Array(buffer);

        this.log(`Buffer carregado na memória. Tamanho: ${uint8Array.length}`, 'success', 'MEMORY');

        // Gerar Hexdump dos primeiros 1024 bytes
        this.hexDump = [];
        const limit = Math.min(uint8Array.length, 1024);
        for (let i = 0; i < limit; i++) {
          const hex = uint8Array[i].toString(16).toUpperCase().padStart(2, '0');
          this.hexDump.push(hex);
        }
        this.log(`Hexdump gerado para os primeiros ${limit} bytes.`, 'info', 'HEX');

        // Verificar assinaturas
        this.checkSignatures(uint8Array);

        // Análise de entropia (fake)
        this.calculateEntropy(uint8Array);
      };
      reader.onerror = () => {
        this.log('Erro ao ler arquivo.', 'error', 'READER');
      };
      reader.readAsArrayBuffer(this.fileSelected);
    },

    checkSignatures(uint8Array) {
      this.log('Iniciando verificação de assinaturas (Magic Bytes)...', 'process', 'SIG_SCAN');

      let matches = 0;

      for (const sig of this.magicSignatures) {
        // Verificar se o arquivo é grande o suficiente para conter a assinatura no offset
        if (uint8Array.length < sig.offset + sig.bytes.length) {
          continue;
        }

        let match = true;
        for (let i = 0; i < sig.bytes.length; i++) {
          const fileByte = uint8Array[sig.offset + i].toString(16).toUpperCase().padStart(2, '0');
          if (fileByte !== sig.bytes[i]) {
            match = false;
            break;
          }
        }

        if (match) {
          // Verificação secundária se existir
          if (sig.subCheck) {
             if (uint8Array.length < sig.subCheck.offset + sig.subCheck.bytes.length) {
               match = false;
             } else {
               for (let j = 0; j < sig.subCheck.bytes.length; j++) {
                 const subByte = uint8Array[sig.subCheck.offset + j].toString(16).toUpperCase().padStart(2, '0');
                 if (subByte !== sig.subCheck.bytes[j]) {
                   match = false;
                   break;
                 }
               }
             }
          }
        }

        if (match) {
          this.log(`ASSINATURA DETECTADA: ${sig.name}`, 'warning', 'SIG_SCAN');
          matches++;

          // Lógica especial para assinaturas perigosas
          if (sig.name.includes('VIRUS') || sig.name.includes('MALWARE') || sig.name.includes('HACKER')) {
            this.log('ALERTA DE SEGURANÇA CRÍTICO! ARQUIVO SUSPEITO!', 'error', 'SECURITY');
          }
        }
      }

      if (matches === 0) {
        this.log('Nenhuma assinatura conhecida detectada. Formato desconhecido ou RAW.', 'warning', 'SIG_SCAN');
      } else {
        this.log(`Verificação concluída. ${matches} assinaturas correspondentes encontradas.`, 'success', 'SIG_SCAN');
      }
    },

    calculateEntropy(uint8Array) {
      this.log('Calculando entropia de Shannon (Simulado)...', 'process', 'MATH');
      // Simulação de cálculo pesado
      let sum = 0;
      for(let i=0; i<Math.min(uint8Array.length, 5000); i++) {
        sum += uint8Array[i];
      }
      const avg = sum / Math.min(uint8Array.length, 5000);
      this.log(`Média de valor de byte: ${avg.toFixed(2)}`, 'info', 'MATH');

      if (avg > 200) {
        this.log('Alta densidade de dados. Possível arquivo comprimido ou criptografado.', 'info', 'MATH');
      } else if (avg < 50) {
        this.log('Baixa densidade de dados. Possível arquivo esparso.', 'info', 'MATH');
      }
    },

    startPixelSimulation() {
      this.log('Iniciando simulação de análise pixel a pixel...', 'process', 'VISION');

      // Simula um loop lento
      let progress = 0;
      const total = 100;

      const interval = setInterval(() => {
        progress += 5;
        if (progress % 20 === 0) {
          this.log(`Analisando região ${progress/20} de 5...`, 'info', 'VISION');

          // Gerar "achados" aleatórios
          const rand = Math.random();
          if (rand > 0.8) {
            this.log('Detectado padrão de ruído ISO elevado.', 'warning', 'VISION');
          } else if (rand > 0.9) {
            this.log('Detectada aberração cromática.', 'warning', 'VISION');
          }
        }

        if (progress >= total) {
          clearInterval(interval);
          this.log('Análise de pixels concluída.', 'success', 'VISION');
        }
      }, 300);
    },

    checkMetadata() {
      this.log('Extraindo metadados EXIF/IPTC/XMP...', 'process', 'META');

      // Fake metadata extraction
      setTimeout(() => {
        this.log('EXIF: Make = "Camera Manufacturer Inc."', 'info', 'META');
        this.log('EXIF: Model = "SuperLens 3000"', 'info', 'META');
        this.log('EXIF: ExposureTime = "1/100"', 'info', 'META');
        this.log('EXIF: FNumber = "f/2.8"', 'info', 'META');
        this.log('EXIF: ISO = "400"', 'info', 'META');
        this.log('EXIF: DateTimeOriginal = "2023:01:01 12:00:00"', 'info', 'META');
        this.log('GPS: Latitude = "0.0000 N"', 'warning', 'META');
        this.log('GPS: Longitude = "0.0000 E"', 'warning', 'META');
        this.log('IPTC: Keywords = "food, recipe, delicious"', 'info', 'META');
        this.log('XMP: CreatorTool = "Adobe Photoshop 2024"', 'info', 'META');
        this.log('Metadados analisados com sucesso.', 'success', 'META');
      }, 1000);
    },

    getByteClass(byte) {
      const val = parseInt(byte, 16);
      if (val === 0) return 'byte-null';
      if (val === 255) return 'byte-ff';
      if (val >= 32 && val <= 126) return 'byte-ascii'; // Printable ASCII
      return 'byte-data';
    }
  }
}
</script>

<style scoped>
.complex-image-processor {
  border: 2px solid #444;
  background: #222;
  color: #eee;
  padding: 20px;
  font-family: 'Consolas', 'Monaco', monospace;
  margin: 20px 0;
}

.upload-section {
  border: 1px dashed #666;
  padding: 20px;
  text-align: center;
  margin-bottom: 20px;
}

.file-info {
  margin-top: 10px;
  text-align: left;
  background: #333;
  padding: 10px;
  border-radius: 4px;
}

.analysis-controls {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

button {
  background: #0056b3;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  font-family: inherit;
}

button:hover {
  background: #004494;
}

.hex-dump-viewer {
  background: #000;
  border: 1px solid #555;
  padding: 10px;
  margin-bottom: 20px;
  height: 200px;
  overflow-y: auto;
}

.hex-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(25px, 1fr));
  gap: 2px;
  font-size: 12px;
}

.hex-byte {
  text-align: center;
  padding: 2px;
}

.byte-null { color: #555; }
.byte-ff { color: #ff5555; font-weight: bold; }
.byte-ascii { color: #55ff55; }
.byte-data { color: #aaa; }

.log-console {
  background: #111;
  border: 1px solid #333;
  padding: 10px;
}

.logs {
  height: 200px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 2px;
  font-size: 13px;
}

.log-info { color: #88ccff; }
.log-success { color: #55ff55; }
.log-warning { color: #ffcc00; }
.log-error { color: #ff5555; font-weight: bold; }
.log-process { color: #cc88ff; }

.timestamp { color: #666; margin-right: 8px; }
.module { color: #888; margin-right: 8px; font-weight: bold; }
</style>
