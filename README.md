# Sistema de Processamento Automatizado de Exames Laboratoriais

## 📋 Sobre o Projeto

Projeto desenvolvido como voluntário no **Programa de Extensão Universitária da UFC** para o projeto de *"Avaliação dos indicadores antropométricos e hematológicos em crianças entre 4 a 12 anos assistidas pelo Lions Clube de Acaraú Ceará, Escola Municipal de Ensino Infantil e Ensino Fundamental Comissário Francisco Barbosa em Maracanaú - Ceará e pelos adolescentes assistidos pela Coordenadoria de Desenvolvimento Familiar (CDFAM)"*.

### 🎯 Objetivo

Desenvolver uma solução automatizada para extrair, processar e organizar dados de exames laboratoriais em formato PDF, armazenando os resultados de forma estruturada em planilhas Excel para análise epidemiológica e acompanhamento longitudinal de indicadores de saúde.

---

## 🔬 Contexto e Problema

### Situação Inicial
- Centenas de exames laboratoriais recebidos em formato PDF
- Processo manual de transcrição de dados demorado e suscetível a erros
- Necessidade de organizar resultados por paciente e tipo de exame
- Múltiplos formatos de PDF (texto nativo e escaneado)
- Diferentes laboratórios com layouts distintos

### Necessidades Identificadas
1. Extração automática de texto de PDFs
2. Identificação de pacientes nos documentos
3. Extração de datas dos exames
4. Reconhecimento de tipos de exames laboratoriais
5. Extração de valores numéricos e resultados
6. Organização estruturada em planilhas
7. Interface amigável para usuários não técnicos

---

## 🏗️ Arquitetura e Estratégias Técnicas

### 1. **Estrutura Modular do Sistema**

O projeto foi organizado em módulos independentes para facilitar manutenção e escalabilidade:

- **`globals.py`**: Gerenciamento de estado global da aplicação
- **`functions.py`**: Biblioteca de funções de processamento
- **`main.py`**: Loop principal e orquestração do fluxo
- **`start.py`**: Configurações e inicialização de dependências

### 2. **Processamento de PDFs - Abordagem Dual**

#### **Método 1: Extração Direta (PyPDF2)**
- Para PDFs com texto nativo (gerados digitalmente)
- Extração rápida e precisa
- Menor uso de recursos computacionais

```
Fluxo: PDF → PyPDF2 → Texto estruturado
```

#### **Método 2: OCR (Tesseract + pdf2image)**
- Para PDFs escaneados ou imagens
- Conversão PDF → Imagens (300 DPI)
- Processamento de imagem com OpenCV (conversão de cores)
- Reconhecimento de texto com Tesseract em português

```
Fluxo: PDF → Imagens → Pré-processamento → OCR → Texto
```

**Estratégia de Seleção**: O sistema detecta automaticamente qual método usar baseado no conteúdo do arquivo e palavras-chave no nome do arquivo.

### 3. **Reconhecimento de Padrões com Regex**

Implementação de expressões regulares para extrair informações específicas:

#### **Extração de Datas**
- Múltiplos padrões de data reconhecidos (DD/MM/YYYY, DD.MM.YYYY)
- Busca hierárquica em diferentes seções do documento
- Validação de formatos e conversão automática

#### **Extração de Valores Numéricos**
- Identificação de resultados numéricos em contexto
- Tratamento de valores especiais (< , > , ± , etc.)
- Reconhecimento de unidades de medida

#### **Identificação de Exames**
- Nomenclatura configurável via Excel
- Suporte a variações de escrita (GGT, GcT, GeT)
- Agrupamento de exames relacionados

### 4. **Sistema de Configuração Dinâmica**

#### **Planilha "Exames"**
Estrutura configurável que permite adicionar novos tipos de exames sem alterar código:

- **Nome do Exame**: Identificador principal
- **Unidade**: Unidade de medida (opcional)
- **Tipo**: Método de extração (0-35, cada um com estratégia específica)

**Tipos de Extração Implementados**:
- **Tipo 0**: Busca por "RESULTADO" com extração numérica
- **Tipo 1**: Primeira linha numérica após identificação
- **Tipo 5**: Valor dentro de range específico (ex: INR < 15)
- **Tipo 6**: Substituição de caracteres especiais antes da extração
- **Tipo 10-11**: Extração baseada em delimitadores específicos
- **Tipo 15**: Extração de conclusões textuais
- **Tipo 20-35**: Métodos especializados para formatos específicos

### 5. **Interface Gráfica Multi-Janela (PySimpleGUI)**

#### **Padrão de Janelas Modais**
Sistema de 8 tipos de janelas diferentes, cada uma com propósito específico:

- **Janela 0**: Seleção de arquivos (Excel + PDFs)
- **Janela 1**: Visualização de pacientes cadastrados
- **Janela 2**: Gerenciamento de exames configurados
- **Janela 3**: Edição manual de resultados (modelo padrão)
- **Janela 4**: Visualização do texto extraído (debug)
- **Janela 5**: Processamento de exames virais (BKV, CMV, EBV)
- **Janela 6**: Histórico de processamento
- **Janela 7**: Modelo novo de exames (NEWMODEL)

#### **Sistema de Layout Dinâmico**
- Geração programática de campos de entrada
- Adição/remoção de linhas em tempo real
- Sistema de "soft delete" (esconder ao invés de deletar)

### 6. **Estratégias de Extração Inteligente**

#### **Método de Substring Contextual**
Função `get_substring()` que extrai contexto ao redor de palavras-chave:

1. Localiza grupo ou exame no texto
2. Extrai janela de texto (tamanho configurável)
3. Remove marcadores do próprio exame
4. Processa o contexto restante

**Escalas ajustáveis**:
- `scale_1`: Tamanho da janela inicial (200-1000 caracteres)
- `scale_2`: Tamanho da janela refinada (50-200 caracteres)

#### **Busca Hierárquica de Pacientes**
Sistema que percorre lista de pacientes cadastrados tentando identificá-los no texto do PDF, com fallback para entrada manual.

#### **Contador de Ocorrências**
Verifica quantas vezes cada exame configurado aparece no PDF para:
- Evitar duplicações
- Alertar sobre múltiplas ocorrências
- Validar completude do processamento

### 7. **Persistência de Dados no Excel**

#### **Estrutura de Planilhas**

**Planilhas de Entrada**:
- `Pacientes`: Nome e prontuário
- `Exames`: Configuração de exames disponíveis

**Planilhas de Saída**:
- `Resultados-P`: Organização por paciente (colunas)
- `Resultados-E`: Organização por exame (colunas)
- `Resultados-[VÍRUS]`: Planilhas específicas (CMV, BKV, EBV)

#### **Estratégia de Escrita Incremental**
```
1. Verifica se coluna do paciente/exame existe
2. Se não existe, cria nova coluna com cabeçalhos
3. Identifica última linha preenchida
4. Adiciona novos resultados sequencialmente
5. Salva e fecha workbook
```

**Vantagens**:
- Não sobrescreve dados existentes
- Suporta múltiplas adições ao longo do tempo
- Mantém histórico completo

### 8. **Sistema de Histórico e Rastreabilidade**

Implementação de registro de todas as operações:

**Estados Rastreados**:
- `Aberto`: PDF foi carregado no sistema
- `Lido`: PDF foi processado automaticamente
- `Concluído`: Dados salvos no Excel
- `Fechado`: Usuário saiu sem salvar
- `Fechado e Cancelado`: Operação cancelada explicitamente

**Informações Registradas**:
- Nome do arquivo PDF
- Status da operação
- Timestamp (data/hora completos)

**Funcionalidade Anti-duplicação**:
- Verifica se PDF já foi marcado como "Concluído"
- Alerta o usuário antes de reprocessar
- Exibe histórico completo de processamentos anteriores

### 9. **Tratamento de Casos Especiais**

#### **Detecção Automática de Vírus**
Sistema identifica tipo de exame viral pelo nome do arquivo:
- `BKV` no nome → Processa como BK Virus
- `CMV` no nome → Processa como Citomegalovírus  
- `EBV` no nome → Processa como Epstein-Barr Vírus
- `NEWMODEL` → Usa processamento alternativo

#### **Normalização de Dados**
- Remoção de caracteres especiais em resultados
- Conversão de formatos de data
- Limpeza de espaços e quebras de linha
- Tratamento de valores com símbolos (< , > , etc.)

#### **Validação de Dados**
```python
- Verifica se valor é número (isfloat)
- Valida formato de datas (isdate)
- Confirma presença de campos obrigatórios
- Alerta sobre campos vazios antes de salvar
```

---

## 🔧 Tecnologias e Bibliotecas Utilizadas

### **Core do Sistema**
- **Python 3.x**: Linguagem principal
- **PySimpleGUI**: Interface gráfica
- **openpyxl**: Manipulação de arquivos Excel

### **Processamento de PDFs**
- **PyPDF2**: Extração de texto de PDFs nativos
- **pdf2image**: Conversão de PDF para imagens
- **Poppler**: Biblioteca backend para pdf2image

### **OCR e Processamento de Imagem**
- **Tesseract OCR**: Reconhecimento óptico de caracteres
- **pytesseract**: Wrapper Python para Tesseract
- **OpenCV (cv2)**: Pré-processamento de imagens
- **NumPy**: Manipulação de arrays de imagens

### **Utilitários**
- **re (regex)**: Extração de padrões de texto
- **datetime**: Manipulação de datas e timestamps

---

## 📊 Fluxo de Processamento

### **Fluxo Principal**

```
1. INICIALIZAÇÃO
   ├─ Carregar Excel (pacientes + exames configurados)
   └─ Criar interface gráfica

2. SELEÇÃO DE ARQUIVOS
   ├─ Usuário seleciona Excel base
   └─ Usuário seleciona PDF(s) para processar

3. DETECÇÃO DE TIPO
   ├─ Verifica nome do arquivo
   ├─ Detecta se é exame viral (BKV/CMV/EBV)
   └─ Escolhe janela de processamento apropriada

4. EXTRAÇÃO DE TEXTO
   ├─ Tenta método PyPDF2 (padrão)
   └─ Se falhar, usa OCR (Tesseract)

5. IDENTIFICAÇÃO AUTOMÁTICA
   ├─ Busca nome do paciente no texto
   ├─ Extrai data do exame
   └─ Identifica exames presentes

6. INTERFACE DE EDIÇÃO
   ├─ Exibe campos pré-preenchidos
   ├─ Permite edição manual
   ├─ Permite adicionar/remover exames
   └─ Botão "Ler PDF" para processamento automático

7. EXTRAÇÃO DE RESULTADOS
   ├─ Para cada exame identificado:
   │  ├─ Obtém tipo de extração configurado
   │  ├─ Executa método correspondente
   │  └─ Armazena resultado
   └─ Preenche campos na interface

8. VALIDAÇÃO
   ├─ Verifica campos obrigatórios preenchidos
   ├─ Valida formatos de data
   └─ Confirma dados numéricos

9. SALVAMENTO
   ├─ Organiza dados em matriz
   ├─ Localiza/cria colunas no Excel
   ├─ Insere resultados incrementalmente
   └─ Atualiza histórico

10. FINALIZAÇÃO
    ├─ Registra operação no histórico
    ├─ Exibe mensagem de sucesso
    └─ Prepara para próximo PDF
```

### **Fluxo de Decisão para Tipos de Exame**

```
PDF Identificado
    │
    ├─ Contém "BKV/CMV/EBV"?
    │   └─ Sim → Janela 5 (Viral)
    │
    ├─ Contém "NEWMODEL"?
    │   └─ Sim → Janela 7 (Novo Modelo)
    │
    └─ Padrão → Janela 3 (Modelo Padrão)
```

---

## 🎯 Estratégias de Design e Boas Práticas

### **1. Separação de Responsabilidades**
- Lógica de negócio separada da interface
- Funções especializadas e reutilizáveis
- Estado global gerenciado centralmente

### **2. Configuração sobre Código**
- Exames configurados via Excel, não hard-coded
- Métodos de extração parametrizados
- Fácil adição de novos tipos sem modificar código

### **3. Tolerância a Falhas**
- Try-except em operações críticas
- Mensagens de erro descritivas
- Fallback para entrada manual quando automação falha

### **4. Experiência do Usuário**
- Feedback visual constante
- Botões contextuais (aparecem quando necessário)
- Sistema de desfazer operações
- Histórico acessível

### **5. Rastreabilidade**
- Registro de todas as operações
- Timestamps em todas as ações
- Prevenção de reprocessamento acidental

### **6. Escalabilidade**
- Sistema de tipos de extração extensível (0-35+)
- Múltiplas janelas para diferentes fluxos
- Suporte a processamento em lote

---

## 📈 Resultados e Impacto

### **Ganhos Quantitativos**
- ⏱️ Redução de tempo: ~90% em relação ao processo manual
- 🎯 Precisão: Redução significativa de erros de transcrição
- 📊 Volume: Capacidade de processar centenas de exames

### **Ganhos Qualitativos**
- ✅ Padronização do formato de dados
- ✅ Rastreabilidade completa das operações
- ✅ Interface acessível para não programadores
- ✅ Histórico auditável de processamentos

### **Aplicação no Projeto**
O sistema possibilitou o acompanhamento longitudinal eficiente dos indicadores hematológicos das crianças e adolescentes assistidos, contribuindo para:
- Identificação precoce de alterações nutricionais
- Monitoramento de indicadores de saúde
- Geração de dados epidemiológicos para análise
- Suporte à tomada de decisão clínica

---

## 📚 Publicações Científicas

Este projeto contribuiu para a produção de conhecimento científico na área de saúde pública e epidemiologia. Artigos e trabalhos acadêmicos baseados nos dados processados por este sistema:

### Artigos Publicados
- **[Avaliação dos indicadores antropométricos e hematológicos](https://repositorio.ufc.br/handle/riufc/57355)** - Repositório Institucional UFC
- **[Efeito da imunossupressão sobre a atividade de enzimas de avaliação da função hepática...](https://periodicos.unichristus.edu.br/jhbs/article/view/5771)** - Revista de Saúde e Ciências Biológicas
- **[Perfil da infecção por poliomavírus em pacientes transplantados renais...](https://periodicos.unichristus.edu.br/jhbs/article/view/5445)** - Revista de Saúde e Ciências Biológicas

*Para mais informações sobre publicações relacionadas ao projeto, consulte o repositório institucional da UFC.*

---

## 🔒 Nota sobre Código-Fonte

O código-fonte completo deste projeto **não está disponível publicamente** por questões de direitos autorais e privacidade dos dados processados. Esta documentação apresenta as estratégias, metodologias e arquitetura do sistema para fins de **portfólio acadêmico** e demonstração de competências técnicas.

---

## 👨‍💻 Autor

**Desenvolvedor Voluntário**  
Programa de Extensão Universitária - Universidade Federal do Ceará (UFC)

---

## 📝 Licença

Este projeto foi desenvolvido para uso interno do programa de extensão universitária. Todos os direitos reservados.

---

## 📞 Contato

Para mais informações sobre o projeto de extensão ou metodologias aplicadas, entre em contato através dos canais oficiais da UFC.

---

**Última atualização**: Outubro de 2025
