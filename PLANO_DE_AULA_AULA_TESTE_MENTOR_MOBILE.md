# Plano de Aula - Aula Teste (20 min)

## 1) Identificacao
- **Processo Seletivo:** 03004/2025 - Mentor Educacional de TI (Horista) - Desenvolvimento Mobile (Dart e Flutter)
- **Tema da Aula Teste:** Aplicativo mobile feito com Dart, Flutter e Firebase com funcionalidades de GPS, Camera, Notificacoes e APIs
- **Candidato(a):** [Seu nome completo]
- **Data da apresentacao:** [Preencher]
- **Duracao da aula teste:** 20 minutos
- **Publico-alvo simulado:** Turma iniciante/intermediaria em Flutter

---

## 2) Objetivo Geral
Apresentar, de forma didatica e pratica, como projetar e implementar um aplicativo mobile em Flutter integrado ao Firebase, incluindo uso de GPS, Camera, Notificacoes e consumo de APIs externas.

## 3) Objetivos Especificos
Ao final da aula, a turma devera ser capaz de:
1. Entender uma arquitetura base para app Flutter com servicos e camadas.
2. Integrar Firebase Authentication e Cloud Firestore no fluxo principal.
3. Capturar localizacao com GPS e aplicar validacoes simples de contexto.
4. Capturar imagem com Camera e persistir no Firebase Storage.
5. Configurar notificacoes (Firebase Cloud Messaging + notificacao local).
6. Consumir API REST externa e tratar estados de carregamento/erro.

---

## 4) Pre-requisitos
- Conhecimentos basicos de Dart e widgets Flutter.
- Conhecimento introdutorio de JSON e HTTP.
- Android Studio/VS Code com Flutter SDK configurado.
- Emulador/dispositivo com permissao de localizacao e camera.

## 5) Recursos Didaticos
- Slides curtos (arquitetura + fluxo funcional).
- Projeto base Flutter preparado para demonstracao.
- Conta Firebase (Auth, Firestore, Storage, FCM) ja criada.
- Quadro virtual (ou slide de resumo) para consolidar conceitos.

---

## 6) Conteudo Programatico da Aula
1. Problema real de negocio e requisitos funcionais.
2. Estrutura de pastas e separacao de responsabilidades no Flutter.
3. Integracao com Firebase (Auth, Firestore, Storage, Messaging).
4. GPS e Camera: permissoes, captura e persistencia.
5. APIs REST: consumo, mapeamento de modelos e tratamento de falhas.
6. Boas praticas: logs, estado de tela, fallback e seguranca.

---

## 7) Metodologia
- **Abertura contextualizada (problema real)**
- **Exposicao dialogada com apoio visual**
- **Live coding guiado por blocos curtos**
- **Checkpoints rapidos de entendimento**
- **Fechamento com recap e trilha de evolucao**

---

## 8) Roteiro Minuto a Minuto (20 min)

### 00:00 - 02:00 | Abertura
- Apresentacao do cenario: "App de ocorrencias em campo com foto, localizacao e alertas".
- Objetivo da aula: sair com mapa mental completo da solucao.

### 02:00 - 05:00 | Arquitetura da Solucao
- Exibir diagrama simples:
  - Flutter UI -> Controller/State -> Services -> Firebase/API
- Explicar por que separar camadas facilita manutencao e testes.

### 05:00 - 08:00 | Firebase Base
- Mostrar inicializacao do Firebase no app.
- Demonstrar login simples (Auth) e escrita de um registro (Firestore).

### 08:00 - 11:00 | GPS
- Solicitar permissao de localizacao.
- Capturar latitude/longitude e salvar no Firestore com timestamp.
- Boas praticas: tratar permissao negada e localizacao indisponivel.

### 11:00 - 14:00 | Camera
- Capturar foto com plugin de camera/image picker.
- Fazer upload para Firebase Storage.
- Salvar URL da imagem vinculada ao registro no Firestore.

### 14:00 - 17:00 | Notificacoes
- Explicar diferenca entre notificacao local e push.
- Mostrar fluxo FCM: token, envio e recebimento.
- Exemplo: notificar "nova ocorrencia atribuida".

### 17:00 - 19:00 | API Externa
- Consumir endpoint REST (ex.: dados de apoio da operacao).
- Tratar loading, erro e sucesso.
- Mapear JSON para modelo Dart de forma segura.

### 19:00 - 20:00 | Fechamento
- Recap: Flutter + Firebase + GPS + Camera + Notificacoes + API.
- Proximo passo sugerido: offline-first com cache local e fila de sincronizacao.

---

## 9) Estrategia de Avaliacao (durante a aula)
- Perguntas de checkpoint:
  - "Onde voce colocaria a regra de negocio dessa funcionalidade?"
  - "Como trataria permissao de GPS negada sem quebrar UX?"
  - "Qual a diferenca entre Firestore e API externa neste fluxo?"
- Criterios observados:
  - Clareza tecnica
  - Sequencia logica
  - Didatica e comunicacao
  - Capacidade de adaptacao e troubleshooting

---

## 10) Plano B (contingencia tecnica)
Se houver falha de internet ou Firebase:
1. Executar demo com dados mock locais (JSON).
2. Simular envio de notificacao local.
3. Mostrar arquitetura e trechos chave ja preparados em slide/codigo.

---

## 11) Encerramento e Ponte para Bate-papo (20 min seguintes)
- Topicos para perguntas da banca:
  - Escalabilidade da arquitetura
  - Seguranca (regras do Firestore e Storage)
  - Qualidade (testes, monitoramento, logs)
  - Estrategias pedagogicas para turmas com niveis diferentes

---

## 12) Checklist de Preparacao (antes da apresentacao)
- [ ] Projeto compila no dispositivo/emulador
- [ ] Firebase conectado e colecoes de teste criadas
- [ ] Permissoes de GPS e Camera validadas
- [ ] API de exemplo respondendo corretamente
- [ ] Slides enxutos (max. 8 a 10)
- [ ] Cronometro treinado para 20 min

