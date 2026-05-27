# Estrutura de Classes - Sistema SOS Mulher

Este documento apresenta a modelagem conceitual da arquitetura de classes do projeto **SOS Mulher** (PWA), mapeando os atributos e métodos de acordo com o Diagrama de Casos de Uso.

---

## 1. Bloco de Entidades (Models)

### Classe: Usuario
Representa a usuária do aplicativo, seus dados cadastrais e o vínculo com suas ferramentas de segurança.
* **Atributos:**
  * id: int
  * nome: string
  * email: string
  * telefone: string
  * senhaHash: string
  * dataCadastro: DateTime
* **Métodos:**
  * realizarCadastroInicial()
  * consultarHistorico()
  * configurarPerfil()

### Classe: Contato
Representa os contatos de emergência que receberão os alertas de socorro.
* **Atributos:**
  * id: int
  * idUsuario: int
  * nome: string
  * telefoneWhatsApp: string
  * grauParentesco: string
* **Métodos:**
  * gerenciarContatos()

---

## 2. Bloco de Alertas e Monitoramento (Core)

### Classe Abstrata: Alerta
Classe base que define a estrutura comum de qualquer disparo de pânico no sistema.
* **Atributos:**
  * id: int
  * idUsuario: int
  * dataHoraDisparo: DateTime
  * latitude: double
  * longitude: double
  * status: string (Ex: "Ativo", "Encerrado")
  * tokenLinkUnico: string
* **Métodos:**
  * salvarEmBanco()

### Classe: AlertaManual (Herda de Alerta)
Mapeia o acionamento físico feito pela usuária por meio do botão principal do PWA.
* **Métodos:**
  * acionarAlertaSOS()

### Classe: AlertaAutomatico (Herda de Alerta)
Mapeia o disparo inteligente do sistema caso regras de segurança sejam violadas de forma autônoma.
* **Atributos:**
  * regraViolada: string (Ex: "Tempo de Check-in expirado")
* **Métodos:**
  * gerarAlertaAutomatico()

### Classe: CheckIn
Gerencia a funcionalidade de monitoramento preventivo por tempo cronometrado.
* **Atributos:**
  * id: int
  * idUsuario: int
  * dataHoraInicio: DateTime
  * tempoEstimadoMinutos: int
  * statusCheckIn: string (Ex: "Pendente", "Concluído", "Excedido")
* **Métodos:**
  * iniciarCheckIn()

---

## 3. Bloco de Integrações Externas e Social (Services)

### Classe: EnviarWhatsApp
Responsável pela comunicação técnica e envio de mensagens através da API externa (UltraMsg).
* **Atributos:**
  * apiUrl: string
  * apiToken: string
* **Métodos:**
  * enviarWhatsApp(telefone: string, mensagem: string)

### Classe: RegistrarOcorrencia
Responsável por formatar e enviar os dados coletados para integração com o sistema de segurança pública.
* **Atributos:**
  * endpointGoverno: string
* **Métodos:**
  * registrarOcorrenciaBO(dadosAlerta: Alerta)

### Classe: Comunidade
Gerencia o ambiente social, fórum e os relatos compartilhados entre as usuárias do ecossistema.
* **Atributos:**
  * idPost: int
  * conteudoRelato: string
  * dataPublicacao: DateTime
* **Métodos:**
  * participarDaComunidade()
