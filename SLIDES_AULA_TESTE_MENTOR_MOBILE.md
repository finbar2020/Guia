---
marp: true
theme: default
paginate: true
size: 16:9
---

# Aula Teste (20 min)
## Flutter + Firebase + GPS + Camera + Notificacoes + API

**Processo Seletivo:** 03004/2025 - Mentor Educacional de TI (Horista)  
**Candidato:** Vinicius Guidolin dos Santos  
**Publico-alvo:** turma iniciante/intermediaria em Flutter

---

# Objetivo da aula

Apresentar como projetar e implementar um app mobile em Flutter com:

- autenticacao e dados no Firebase
- captura de localizacao (GPS)
- captura de imagem (Camera)
- notificacoes locais e push (FCM)
- consumo de API REST externa

**Resultado esperado:** sair com um mapa mental completo da solucao.

---

# Cenario real de negocio

### "App de ocorrencias em campo"

Necessidades do app:

1. registrar ocorrencia com foto e geolocalizacao
2. persistir dados na nuvem
3. alertar equipe responsavel em tempo real
4. buscar dados de apoio via API externa

---

# Arquitetura proposta (simples e escalavel)

```text
Flutter UI
   |
Controller / State
   |
Services
  |------ Firebase (Auth, Firestore, Storage, FCM)
  |
  +------ API REST externa
```

Por que separar camadas?

- facilita manutencao
- melhora testabilidade
- reduz acoplamento

---

# Bloco 1 - Firebase base

Componentes:

- **Firebase Auth** -> login simples
- **Cloud Firestore** -> registros da ocorrencia
- **Firebase Storage** -> imagem capturada
- **Firebase Messaging (FCM)** -> notificacoes push

Demo rapida:

1. inicializacao do Firebase
2. autenticacao
3. escrita de 1 registro no Firestore

---

# Bloco 2 - GPS e Camera

### GPS
- solicitar permissao de localizacao
- capturar latitude/longitude + timestamp
- salvar no Firestore
- tratar permissao negada e indisponibilidade

### Camera
- capturar foto (camera/image_picker)
- upload no Firebase Storage
- salvar URL vinculada ao registro

---

# Bloco 3 - Notificacoes e API externa

### Notificacoes
- diferenca entre notificacao local e push
- fluxo FCM: token -> envio -> recebimento
- exemplo: "nova ocorrencia atribuida"

### API REST
- requisicao HTTP para endpoint externo
- estados de tela: loading, sucesso e erro
- mapeamento seguro de JSON -> modelo Dart

---

# Roteiro minuto a minuto (20 min)

- **00:00-02:00** Abertura e contexto
- **02:00-05:00** Arquitetura da solucao
- **05:00-08:00** Firebase base
- **08:00-11:00** GPS
- **11:00-14:00** Camera
- **14:00-17:00** Notificacoes
- **17:00-19:00** API externa
- **19:00-20:00** Fechamento

---

# Checkpoints de avaliacao durante a aula

Perguntas para turma/banca:

1. Onde fica a regra de negocio dessa funcionalidade?
2. Como tratar permissao de GPS negada sem quebrar UX?
3. Qual a diferenca entre Firestore e API externa neste fluxo?

Criterios observados:

- clareza tecnica
- sequencia logica
- didatica e comunicacao
- troubleshooting

---

# Plano B + fechamento

Se houver falha de internet/Firebase:

1. usar dados mock locais (JSON)
2. simular notificacao local
3. mostrar arquitetura e trechos-chave preparados

Fechamento:

- recap do fluxo completo
- proximo passo: **offline-first** (cache + fila de sincronizacao)
- abertura para perguntas sobre escalabilidade, seguranca e qualidade
