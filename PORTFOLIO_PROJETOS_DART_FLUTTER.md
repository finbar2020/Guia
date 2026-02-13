# Portfolio de Projetos - Dart e Flutter

## Dados do(a) Candidato(a)
- **Nome:** Vinicius Guidolin dos Santos
- **Contato:** viguidolin@gmail.com | 44 99128-8919 | https://www.linkedin.com/in/vinicius-guidolin-ab5472ab/
- **Objetivo deste documento:** Apresentar 2 cases de apps Flutter com foco em contexto, solucao, ferramentas e resultados.

---

## Case 1 - Guia de Moteis (catalogo mobile com Flutter)

### 1. Contexto do problema
Havia necessidade de um app mobile para consulta de moteis e suites, com experiencia simples de navegacao, exibicao de detalhes e organizacao de dados vindos de estrutura JSON. O desafio era transformar um dataset extenso em uma interface leve e clara para o usuario final.

### 2. Solucao desenvolvida
Foi desenvolvido um aplicativo Flutter com:
- Tela de listagem de moteis.
- Navegacao para tela de detalhes com suites e periodos/precos.
- Mapeamento de JSON para modelos tipados (motel/suite).
- Gerenciamento de estado com `provider`.
- Camada de cliente para leitura/processamento de dados mock (pronta para evolucao para API real).
- Testes do controller cobrindo cenarios de sucesso e erro.

### 3. Ferramentas utilizadas
- **Linguagem/Framework:** Dart, Flutter
- **Estado:** Provider
- **Dados/API:** JSON local + camada `ApiClient` para integracao
- **Qualidade:** flutter_test, mockito
- **Arquitetura:** organizacao por feature (dados, dominio, apresentacao)
- **Build/env:** flutter_flavor (dev/hom)

### 4. Meu papel no projeto
- Estruturacao do app e fluxo de navegacao.
- Implementacao de modelos de dominio e parse JSON.
- Implementacao da camada de controle de estado.
- Implementacao de testes de unidade no controller.

### 5. Resultados alcancados
- Entrega de MVP funcional com fluxo completo: listagem -> detalhe.
- Base arquitetural preparada para troca de mock por API REST sem refatoracao estrutural.
- Melhor previsibilidade de manutencao por separacao de responsabilidades.
- Inclusao de testes de unidade para reduzir regressao em cenarios criticos.

### 6. Evidencias
- Repositorio/codigo-fonte: [Link do repositorio]
- Capturas de tela: [Inserir imagens]
- Video demonstracao: [Opcional]

---

## Case 2 - App de Vistorias em Campo (projeto anonimizado)

### 1. Contexto do problema
Empresa do setor [anonimizado] precisava registrar vistorias externas em tempo real. As equipes em campo enfrentavam retrabalho por uso de planilhas manuais, falta de rastreabilidade e demora na comunicacao com a central.

### 2. Solucao desenvolvida
Foi desenvolvido um app Flutter integrado ao Firebase e APIs corporativas com os seguintes fluxos:
- **Autenticacao e perfil:** Firebase Authentication.
- **Registro de vistoria:** formulario com dados tecnicos e status.
- **GPS:** captura de localizacao e validacao de ponto de atendimento.
- **Camera:** captura de evidencias fotograficas com upload em nuvem.
- **Notificacoes:** push com Firebase Cloud Messaging para novas tarefas e alteracoes de status.
- **APIs REST:** integracao com sistema legado para sincronizacao de ordens de servico e retorno de status.

### 3. Ferramentas utilizadas
- **Linguagem/Framework:** Dart, Flutter
- **Backend BaaS:** Firebase (Auth, Firestore, Storage, Cloud Messaging, Cloud Functions)
- **Geolocalizacao:** geolocator / geocoding
- **Camera/arquivos:** image_picker / camera
- **HTTP:** dio ou http
- **Arquitetura:** camadas + estado reativo (Provider/Bloc, conforme contexto)
- **Observabilidade:** logs estruturados e tratamento de excecoes

### 4. Meu papel no projeto
- Levantamento tecnico com stakeholders e desenho de arquitetura.
- Implementacao de modulos de GPS, camera e sincronizacao.
- Integracao com Firebase e APIs corporativas.
- Suporte em homologacao e estabilizacao para publicacao.

### 5. Resultados alcancados
> Substitua os indicadores abaixo pelos numeros reais do seu projeto.

- Reducao de tempo medio por vistoria: **[X%]**
- Reducao de retrabalho por dados incompletos: **[X%]**
- Aumento de rastreabilidade operacional: **[X%]**
- Melhora no SLA de comunicacao com equipes: **[X%]**

### 6. Boas praticas aplicadas
- Tratamento de permissoes (GPS/camera) com feedback claro ao usuario.
- Estrategia de resiliencia para falhas de rede (fila/reenvio quando aplicavel).
- Validacoes em cliente + backend para consistencia de dados.
- Separacao de regras de negocio para facilitar testes e manutencao.

### 7. Evidencias
- Documento funcional anonimizado: [Anexar]
- Capturas de telas sem dados sensiveis: [Anexar]
- Fluxograma tecnico: [Anexar]

---

## Observacoes finais para submissao no Pandape
- Este portfolio foi escrito em formato tecnico e objetivo, conforme solicitado no processo.
- Para projetos confidenciais, mantenha anonimizado:
  - Nome da empresa/cliente
  - Dados de usuarios
  - Endpoints e segredos de infraestrutura
- Recomenda-se anexar 2 a 4 imagens por case para fortalecer a avaliacao pratica.

